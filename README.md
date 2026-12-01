# Advent of Code 2026 (F#)

## Intro
This year I am solving the assignments using F# and perhaps some libraries like FParsec. I am releasing this repo as a Jupyter Notebook to easier explain how the solutions are reached in a step by step manner with some commentary when needed. Hopefully it will inspire other developers to try F#.

## Install Notebooks (Windows)
### SDKs
I use mise-en-place to manage SDKs
```powershell
winget install --id jdx.mise
```

Install SDKs
```powershell
mise install python
mise use python
mise install dotnet
mise use dotnet
```

### Jypyter Notebooks
```powershell
pip install jupyter
```

Add it to your path:
```powershell
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";<USER_HOME>\AppData\Roaming\Python\<PYTHON_VERSION>\Scripts", "User")
```

### Dotnet tooling
```powershell
dotnet tool install --global microsoft.dotnet-interactive
dotnet interactive jupyter install
```

### Check if kernels are installed
```powershell
jupyter kernelspec list
```
Should list something like:
```powershell
...
Available kernels:
  .net-csharp        <USER_HOME>\AppData\Roaming\jupyter\kernels\.net-csharp
  .net-fsharp        <USER_HOME>\AppData\Roaming\jupyter\kernels\.net-fsharp
  .net-powershell    <USER_HOME>\AppData\Roaming\jupyter\kernels\.net-powershell
  python3            <USER_HOME>\AppData\Roaming\Python\share\jupyter\kernels\python3
...
```

### VS Code
- Install VS Code
- Install Jupyter Notebook extension
- Install C# extension
- Open a ipynb-file and pick a kernel in the menu on the top right (see image)
- Run the ipynb-file

![Swap to F# kernel](assets/kernel.png)