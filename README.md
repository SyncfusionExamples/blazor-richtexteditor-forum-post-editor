# Blazor Rich Text Editor - Forum Post Editor

Simple demo showing a forum-style page built with the Syncfusion [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) component.

## Overview

- Displays a question and a list of answers.
- Provides a Rich Text Editor for composing replies with basic validation.
- Lets users post replies which appear in the answer list (sample data only).

## Features

- **Forum-style content editor** - Demonstrates how to build a rich text editing experience for creating and managing forum posts.
- **Rich text formatting** - Supports formatting options such as bold, italic, underline, lists, links, and text alignment for expressive content creation.
- **Discussion content creation** - Enables users to compose detailed questions, answers, announcements, and discussion topics with rich formatting.
- **Image and Media support** - Allows users to enhance forum posts with images and other embedded content.
- **Structured content authoring** - Provides an organized editing interface for creating readable and engaging forum discussions.
- **Real-time editing experience** - Offers an intuitive editor with immediate visual feedback while composing content.
- **User-friendly toolbar** - Includes commonly used formatting tools to simplify content creation for forum participants.
- **Responsive design** - Delivers a consistent post editing experience across desktop, tablet, and mobile devices.
- **Syncfusion Rich Text Editor integration** - Showcases the use of the Syncfusion Blazor Rich Text Editor as a forum post authoring component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`ForumPostEditorSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the (`ForumPostEditorSample.csproj`) file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## How to use

1. Open the running app in your browser.
2. Read the question and existing answers.
3. Type a reply in the editor, then click "Post Reply". The sample enforces a minimum length for replies.

## Troubleshooting

- If the app does not start, run `dotnet restore` and ensure the solution builds.
- If validation prevents posting, extend the reply text to meet the minimum length.

## Support

This sample is provided for demonstration purposes. For issues, open an issue in the repository.

## See also

- [Online examples](https://blazor.syncfusion.com/demos/rich-text-editor/overview?theme=fluent2)
- [Documentation](https://blazor.syncfusion.com/documentation/rich-text-editor/getting-started-webapp)

>Looking for the full Blazor Rich Text Editor component overview, features, pricing, and documentation? Visit the [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) page.
