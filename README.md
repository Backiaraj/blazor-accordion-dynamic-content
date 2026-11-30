# Accordion Dynamic Content

This repository contains a Blazor Server application that demonstrates how to load dynamic content inside accordion items using the [Blazor Accordion](https://www.syncfusion.com/blazor-components/blazor-accordion) component.

The sample shows how accordion panels can render content dynamically at runtime, allowing developers to defer content loading until an accordion item is expanded.

## Overview

The purpose of this project is to help developers understand how dynamic content can be implemented within the Blazor Accordion component. This approach is useful for improving performance and user experience when working with expandable sections that contain large or conditional content.

## Features

- Integration of the Blazor Accordion component  
- Load content dynamically inside accordion items  
- Expand and collapse accordion panels on demand  
- Efficient rendering of runtime content in Blazor Server applications  

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`DynamicContentSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `DynamicContentSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

- **Documentation:** https://blazor.syncfusion.com/documentation/accordion/getting-started
- **Online sample**: https://blazor.syncfusion.com/demos/accordion/default-functionalities?theme=fluent2
