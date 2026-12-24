# GitHub Copilot Instructions for More Planning (Continued) Mod

## Mod Overview and Purpose
The More Planning (Continued) mod is an update to Alan Dariva's and Usagirei's original mod, designed to enhance the planning and architectural capabilities of the RimWorld game. It provides additional options in the "Architect" menu, allowing for more customizable planning designations. The mod has been updated to no longer require HugsLib as of version 1.6, thanks to contributions from Zaljerem.

## Key Features and Systems
The More Planning (Continued) mod includes the following features:

1. **10 Customizable Planning Designations**: Players can create and customize up to ten different planning designations.
2. **Show/Hide Planning Designations**: Users can toggle the visibility of different planning designations as needed.
3. **Control Planning Opacity**: Players can adjust the opacity of planning designations for better visibility.
4. **Cut/Copy/Paste Planning Designations**: Users can perform standard clipboard operations on planning designations. On RimWorld 1.7, paste rotation and flip shortcuts run through `SelectedProcessInput`, independently of the Architect tab and object selection. `AlwaysDoGuiControls` keeps the rotation buttons available; `DoExtraGuiControls` must not also process shortcuts. Disable the companion More Planning - 1.7 Rotation Fix mod when testing this native fix.
5. **Remove Designations on Build/Deconstruct**: An option to automatically remove planning designations when something is built or deconstructed on top of them.
6. **Shift Key Override**: Holding the shift key allows users to override other planning designations.

## Coding Patterns and Conventions
- **Modular Design**: The mod is structured with separate modules for common functionalities and designators.
- **Design Patterns**: Utilizes design patterns like Singleton for managing resources and designators.
- **Code Comments**: Extensive comments in C# files to explain complex logic and functions.
- **XML Definitions**: XML files are used to define mod-specific properties and behaviors.

## XML Integration
The mod leverages XML files to define various aspects of the mod, including:

1. **DesignationCategories.xml**: Defines categories for different planning designations.
2. **Designators.xml**: Contains definitions for each of the 10 planning designations.
3. **UpdateInfo.xml**: Provides update information and compatibility details.

## Harmony Patching
Harmony is used to patch existing RimWorld methods and add new functionalities without modifying the original game code. The mod uses Harmony patches to:

1. Add new designations to the Architect menu.
2. Modify existing game behaviors to interact with the new planning designations.
3. Implement custom logic for cut, copy, paste, and remove operations.

## Suggestions for Copilot
To ensure effective collaboration with GitHub Copilot, consider the following suggestions:

1. **Frequent Code Reviews**: Regularly review generated code to ensure it adheres to the mod's coding patterns and conventions.
2. **Use of XML Templates**: Provide Copilot with XML templates for defining new designations and categories to maintain consistency.
3. **Documentation**: Maintain detailed documentation of existing code and design patterns to help Copilot understand the mod's architecture.
4. **Feedback Loop**: Incorporate Copilot's suggestions into the mod development process and provide feedback on the quality and relevance of the generated code.

By following these guidelines, developers can leverage GitHub Copilot's capabilities to enhance the More Planning (Continued) mod and maintain high-quality code standards.

## Getting Started with Copilot in More Planning (Continued)
1. **Set Up Copilot**: Follow the GitHub Copilot setup instructions to integrate Copilot into your development environment.
2. **Explore Existing Code**: Familiarize yourself with the existing codebase and its structure to understand how Copilot can assist in development.
3. **Use XML Templates**: Use provided XML templates to generate new designations and categories efficiently.
4. **Implement Harmony Patches**: Use Copilot to generate Harmony patches for extending game functionality without modifying the original codebase.
5. **Continuous Integration**: Regularly update Copilot with the latest code changes to ensure it remains aligned with the mod's development needs.

## Troubleshooting
If you encounter any issues while working with Copilot or integrating it into the More Planning (Continued) mod, consider the following steps:

1. **Check for Errors**: Ensure that all dependencies, including Harmony and XML files, are correctly set up.
2. **Review Logs**: Use the Log Uploader to review logs and identify any errors or issues.
3. **Discord Support**: Utilize the Discord-channel for error-reporting and seek assistance from the community.
4. **Community Contributions**: Encourage community contributions, such as translations and bug fixes, to enhance the mod's functionality.

By following these guidelines and leveraging GitHub Copilot, developers can efficiently enhance the More Planning (Continued) mod and improve the overall planning experience in RimWorld.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- Use SonarQubeMCP to query SonarQube issues and quality gates for this project before addressing SonarQube findings.
- Use RimworldMCP to inspect RimWorld logs, exceptions, loaded mods, and game definitions when relevant.
- Use ModIssuesMCP's `get_mod_issues` tool to retrieve this mod's Trello issues when requested. Pass the absolute mod root containing `About\About.xml` as `mod_path`, not the `Source` folder; if unsure, ask the user. Check the freshness metadata; cached issues may not be current.
- MCP tools may require enabling or approval in Visual Studio. Report unavailable tools or errors rather than guessing results.

