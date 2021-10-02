1. Make sure that both the *Desktop development with C++* workload and the optional *C++ CMake Tools for Windows* package is installed with your version of *Visual Studio*. 
To do so, open *Visual Studio Installer* and select **Modify** on the version of VS you plan on using. On the left panel, make sure that the *Desktop development with C++* workload is checked. On the right, under *Desktop development with C++*, make sure *C++ CMake Tools for Windows* is checked. Then click **Modify** at the bottom and let the installation complete.

<p align="center">
    <img src="https://github.com/GameDevTecnico/cubos/blob/main/images/VisualStudioInstaller1.png" alt="Select modify on the version of *Visual Studio* you have installed in *Visual Studio Installer*">
</p>
<p align="center">
    <img src="https://github.com/GameDevTecnico/cubos/blob/main/images/VisualStudioInstaller2.png" alt="Make sure the right workloads and packages are selected">
</p>

2. Open *Visual Studio* and select the ```Open local folder``` option, and then choose the repository directory. 
3. *CMake* will automatically start configuring the project. Let it do so until it reads ```CMake generation finished.``` in the output window.
4. In the Project Solution window on the right, click on the icon right to the home button (when hovered it says ```Switch between solutions and available views```).

<p align="center">
    <img src="https://github.com/GameDevTecnico/cubos/blob/main/images/VSChangeView.png" alt="```Switch between solutions and available views``` button">
</p>

5. Select ```CMake Targets View``` and then under ```cubos Project``` right-click ```cubos (static library)``` and select **Build**.