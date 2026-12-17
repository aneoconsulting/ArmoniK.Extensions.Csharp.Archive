# Running the DLLWorker on the ArmoniK.Core standalone host

The [standalone host](https://armonikcore.readthedocs.io/en/latest/content/0.installation/8.standalone.html) of ArmoniK.Core runs the control plane and the compute plane in a single .NET process, without Kubernetes, Docker or Terraform. It starts N compute slots, and each slot drives one worker process that you start yourself. This page runs the `DLLWorker` of this repository natively, one per slot, and the end-to-end tests against it.

It was tested on Linux with the .NET 10 SDK only, so every `dotnet` command below selects `net10.0`. For the host's own options, see the ArmoniK.Core page linked above.

## Step 1: Start the host

The end-to-end tests submit to the default partition, which is also the host's, so the host needs no partition setting. Start it with two slots and a short absolute data folder (the slot sockets live in it, and Unix socket paths are limited to about 100 characters). From the folder holding the ArmoniK.Core clone:

```bash
cd ArmoniK.Core/Standalone/src
Standalone__DataFolder=/tmp/armonik Standalone__Slots=2 dotnet run
```

The host listens on `http://localhost:5001` (HTTP/2, no TLS, no authentication) and waits for a worker on `/tmp/armonik/slotN/worker.sock` for each slot `N`.

## Step 2: Build the application package

The `DLLWorker` loads the application from a zip named `<ApplicationName>-v<ApplicationVersion>.zip`, read from a local folder when `FileStorageType=FS`. Build the zip of the end-to-end test worker and copy it into such a folder, from the root of this repository:

```bash
cd Tests/ArmoniK.EndToEndTests/ArmoniK.EndToEndTests.Worker
dotnet publish --self-contained -c Release -r linux-x64 -f net10.0 .
mkdir -p /tmp/armonik/apps
cp ../packages/ArmoniK.EndToEndTests.Worker-v*.zip /tmp/armonik/apps/
```

`Tests/endToEndTests.sh` is not needed here: it reads the cluster address and the shared folder with `kubectl`.

## Step 3: Start one DLLWorker per slot

In one terminal per slot, from the root of this repository:

```bash
cd Worker/src/DLLWorker
N=0   # then N=1 in the second terminal
ComputePlane__WorkerChannel__Address=/tmp/armonik/slot$N/worker.sock \
ComputePlane__WorkerChannel__SocketType=UnixDomainSocket \
ComputePlane__AgentChannel__Address=/tmp/armonik/slot$N/agent.sock \
ComputePlane__AgentChannel__SocketType=UnixDomainSocket \
FileStorageType=FS \
target_data_path=/tmp/armonik/apps \
target_zip_path=/tmp/armonik/dllworker/slot$N/zip \
ServiceAssemblyPath=/tmp/armonik/dllworker/slot$N/assemblies \
dotnet run -f net10.0 --no-launch-profile
```

| Variable | Meaning |
|---|---|
| `ComputePlane__WorkerChannel__Address` | Socket the worker listens on: the `WorkerAddress` the host logs for the slot |
| `ComputePlane__AgentChannel__Address` | Socket of the agent of the slot, which the worker calls |
| `ComputePlane__*__SocketType` | `UnixDomainSocket` |
| `FileStorageType` | `FS`: read the application zips from a local folder (the other value, `S3`, needs an S3 bucket) |
| `target_data_path` | Folder holding the application zips (default `/data`) |
| `target_zip_path` | Folder where the worker copies the zip before extracting it (default `/data`) |
| `ServiceAssemblyPath` | Folder where the worker extracts the application (default `/tmp/assemblies`) |

Give each worker its own `target_zip_path` and `ServiceAssemblyPath`, so that two workers never write the same files. Once both workers listen, the host logs `Compute slot {Slot} started` for each slot. The logs are compact JSON: a message is its template, with its values in separate fields, for instance `"@mt":"Compute slot {Slot} started","Slot":0`, so search for the template, not for `Compute slot 0 started`.

This page does not cover the published image `dockerhubaneo/armonik_worker_dll`.

## Step 4: Run the end-to-end tests

The tests read the control plane address from `Grpc:EndPoint`; the committed `appsettings.json` does not point to the host, so set it in the environment. From the root of this repository:

```bash
cd Tests/ArmoniK.EndToEndTests/ArmoniK.EndToEndTests.Client
Grpc__Endpoint=http://localhost:5001 dotnet test -f net10.0
```

With two slots, 36 tests pass and 1 is skipped, in about two minutes.

## Troubleshooting

**The tests do not end, and the worker logs `Cannot find the FileStorageType in the IConfiguration. Please make sure you have properly set the field [FileStorageType]`.** Set `FileStorageType=FS` and `target_data_path` on every worker.

**The tests do not end, and the host logged `Compute slot {Slot} waits for its worker...` for a slot but never `Compute slot {Slot} started`.** A slot has no worker, or its worker listens on another path than the `WorkerAddress` field of that log line.
