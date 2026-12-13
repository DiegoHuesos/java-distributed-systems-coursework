# Distributed Systems Coursework

I completed these Java and Python exercises for the Distributed Systems course at ITAM, taught by Dr. Octavio Gutiérrez. It covers communication between processes through sockets, remote method calls, message brokers, and web services. The Java RMI calculator is the starting point for a clean clone.

## Exercises

| Topic | Where to look |
| --- | --- |
| Java Remote Method Invocation (RMI) | [RMI](RMI) implements a remote calculator. [RMI_Bolsa_Tareas](RMI_Bolsa_Tareas) contains a separate master-worker exercise with serializable tasks. |
| TCP, UDP, and IP multicast | The standalone labs are among the missing checkouts listed below. [ProyectoAlphaRuben](ProyectoAlphaRuben) contains Java client and server code for TCP, multicast, and RMI. |
| Java Message Service (JMS) | The queue, topic, hot-potato, and financial-system folders are missing from a clean checkout. The repository includes an [ActiveMQ 5.16.4 distribution](apache-activemq-5.16.4) and archives for [hot potato](JMS_Papa_Caliente.zip) and the [financial system](JMS_Sistema_Financiero_DiegoHD.zip). The archives have not been tested as replacements for the missing folders. |
| Python web services | [Flask](Flask) contains an HTTP client/server exercise, [DJANGO](DJANGO) contains Django projects, and [SOAP](SOAP) contains SOAP client and server examples. |
| Supporting material | The repository also includes course material, exam projects, and web exercises. |

## How the Java RMI calculator works

1. The client and server share the [Compute interface](RMI/src/mx/itam/packages/rmi/interfaces/Compute.java), which declares the remote operations `square` and `power`.
2. [ComputeServer](RMI/src/mx/itam/packages/rmi/server/ComputeServer.java) starts an RMI registry on port `1099`, exports its calculator object, and registers the remote reference under the name `Compute`.
3. [ComputeClient](RMI/src/mx/itam/packages/rmi/client/ComputeClient.java) looks up `Compute` in the local registry. The lookup returns a stub, a proxy that sends the method calls and arguments to the server and returns the results to the client. The registry is used for lookup. The calls themselves go to the exported object on a port selected by RMI.

## Run the RMI calculator from a clean clone

Use PowerShell on Windows with a **JDK 8** on your PATH. The example uses the original Java Security Manager and a policy file resolved relative to the `RMI` directory. Run it as a local coursework demo. It requires no IDE, third-party dependencies, database, or separate registry process.

Clone the repository, compile the sources, and start the server in the first PowerShell window.

```powershell
git clone https://github.com/DiegoHuesos/java-distributed-systems-coursework.git
Set-Location .\java-distributed-systems-coursework\RMI
javac -version
$sourceFiles = Get-ChildItem -Path src -Recurse -Filter '*.java' |
    Select-Object -ExpandProperty FullName
$classes = Join-Path ([System.IO.Path]::GetTempPath()) 'sistemas-distribuidos-rmi-classes'
New-Item -ItemType Directory -Force -Path $classes | Out-Null
javac -d $classes $sourceFiles
java '-Djava.rmi.server.hostname=127.0.0.1' -cp $classes mx.itam.packages.rmi.server.ComputeServer
```

Leave the server running. Open a second PowerShell window and run the client from the same `RMI` directory. The first command assumes the window starts in the parent folder where you cloned the repository.

```powershell
Set-Location .\java-distributed-systems-coursework\RMI
$classes = Join-Path ([System.IO.Path]::GetTempPath()) 'sistemas-distribuidos-rmi-classes'
java -cp $classes mx.itam.packages.rmi.client.ComputeClient
```

The client printed the following output in a clean-clone test on Windows with JDK 8 (1.8.0_162).

```text
3^2 = 9.0
3^3 = 27.0
```

Press **Ctrl+C** in the server window when finished.

## Exercises missing from a clean clone

Git stores the following 13 paths as references to commits in separate repositories. The root `.gitmodules` file is missing, so Git has no repository URLs for those paths. A recursive clone or `git submodule update --init --recursive` cannot fetch their contents from this repository as it stands.

| Topic | Missing paths |
| --- | --- |
| TCP sockets | `BaseTCPSocketsLab`, `TCPSockets`, `TCPSocketsLab` |
| UDP sockets | `UDPSockets` |
| IP multicast | `IPMulticast`, `IPMulticastClock` |
| JMS and ActiveMQ | `JMS_Papa_Caliente`, `JMS_Sistema_Financiero`, `JMSqueueAMQ`, `JMStopicAMQ` |
| Task distribution | `BagOfTasks` |
| Serialization | `Serialization` |
| Threads | `hilos` |

Restoring these checkouts requires locating the original repositories and confirming that they still contain the referenced commits. The calculator in `RMI/` is tracked directly and runs independently of these paths.
