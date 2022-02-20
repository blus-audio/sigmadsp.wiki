This is a short tutorial on initially setting up a SigmaStudio project, based on the `ADAU1452` DSP. However, this is the same process for other chipsets.

1. As a first step, create a new project in SigmaStudio under `File -> New Project` and save it to your desired location.
2. Afterwards, switch to the `Hardware Configuration` tab in the project window.
3. Add two blocks from the `Tree ToolBox` on the left to the `Hardware Configuration`: a processor block (in this example, the `ADAU1452`), and a communication channel (here, the `TCPIPADAU1452x`).
4. Connect the two blocks as shown below:

![tcp_ip_hardware_setup](https://user-images.githubusercontent.com/9093113/154837085-d71592c5-3ecf-4491-b71b-8ec189200fea.png)

At this point, setup the connectivity options, by right clicking on the `TCPIP` block and selecting `Show TCPIP Settings`. The following box will appear, allowing you to set the target IP address, where the `sigmadsp-backend` application is listening, as well as its port. The default port for the `sigmadsp` application is `8087`.

![tcp_ip_form](https://user-images.githubusercontent.com/9093113/154837088-aaefd037-86fc-434e-8bd7-4fd0afc611cd.png)

If the `sigmadsp-backend` is already running, you can choose to `Open Connection`.