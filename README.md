![TheWorldBeyond Banner](./Media/CoverMiniLandscape.png "TheWorldBeyond")

# The World Beyond

The World Beyond is a Mixed Reality (MR) project that demonstrates key MR features and how to integrate them into your project using the Presence Platform features.

This codebase serves as a reference and template for MR projects. You can test the experience on [App Lab - The World Beyond](https://www.meta.com/experiences/the-world-beyond/4873390506111025/).

## Project Description

This project showcases the Scene API, Passthrough, Voice SDK, Interaction SDK, and Audio Spatializer features.

Built using the [Unity engine](https://unity.com/) with Unity 6000.0.50f1 or higher, it includes the MRUK (Mixed Reality Utility Kit) package, which provides useful tools and methods for mixed reality experiences.

## How to Run the Project in Unity

1. Use Unity 6000.0.50f1 or higher.
2. Load the [TheWorldBeyond.unity](./Assets/TheWorldBeyond/Scenes/TheWorldBeyond.unity) scene.
3. To test in the Editor, use Quest Link:
    <details>
      <summary><b>Quest Link</b></summary>

    - Enable Quest Link:
        - Put on your headset, go to "Quick Settings", and select "Quest Link" (or "Quest Air Link" if using Air Link).
        - Select your desktop from the list, then select "Launch". This opens the Quest Link app, allowing desktop control from your headset.
    - With the headset on, select "Desktop" from the control panel in front of you. You should see your desktop in VR.
    - Navigate to Unity and press "Play"; the application should launch on your headset automatically.
    - **Note**: For Scene API, room data must exist before connecting the device; disconnect Link, run Room Setup on your Quest, then reconnect Link.
    </details>

4. For Mac users: Build an APK and deploy it to your device.

## Dependencies

This project uses the following plugins and software:

- [Unity](https://unity.com/download) 6000.0.50f1 or higher
- [MRUK (Mixed Reality Utility Kit)](https://developers.meta.com/horizon/documentation/unity/unity-mr-utility-kit-overview/)
- [Meta XR Interaction SDK](https://developers.meta.com/horizon/documentation/unity/unity-isdk-interaction-sdk-overview/)
- [Voice SDK](https://developers.meta.com/horizon/documentation/unity/voice-sdk-overview/)
- [Audio Spatializer](https://developers.meta.com/horizon/documentation/unity/audio-spatializer-features/)

To test this project within Unity, you need:

- [The Meta Quest App](https://www.meta.com/quest/setup/)
- Mac or Windows

## Getting the Code

First, ensure you have Git LFS installed by running:

```sh
git lfs install
```

Then, clone this repository using the "Code" button above or this command:

```sh
git clone https://github.com/oculus-samples/Unity-TheWorldBeyond.git
```

## Documentation

More information is available in the sections below:

- [Scene Structure & Prefabs](./Documentation/SceneStructureAndPrefabs.md)
- [Scene API Guide](./Documentation/SceneAPIGuide.md)
- [Passthrough Implementation](./Documentation/PassthroughImplementation.md)
- [Voice Integration](./Documentation/VoiceIntegration.md)
- [Interaction Systems](./Documentation/InteractionSystems.md)
- [Audio Spatializer](./Documentation/AudioSpatializer.md)
- [Sample Scenes](./Documentation/SampleScenes.md)

## Health & Safety Guidelines

When building mixed reality experiences, evaluate your content to offer users a comfortable and safe experience. Refer to the [Mixed Reality H&S Guidelines](https://developers.meta.com/horizon/design/mr-health-safety-guideline/) before designing and developing your app using this sample project or Presence Platform Features.

## Remarks

* When prompted to update the hand tracking settings, choose "keep OVRHands".
* During the APK build, you may be prompted about "Unsupported Input Handling". Choose "Yes" (Ignore and continue).

## License

The majority of TheWorldBeyond is licensed under [MIT LICENSE](./LICENSE); files from [Text Mesh Pro](https://unity.com/legal/licenses/unity-companion-license) are licensed under their respective terms.

## Contribution

See the [CONTRIBUTING](./CONTRIBUTING.md) file for information on how to contribute.

## Meta VR AI tooling

This repo is wired up for Meta VR AI tooling — `AGENTS.md`, `.vscode/extensions.json`, `.mcp.json`, `.cursor/rules/`, and a few client-specific dotfiles surface the **Meta VR extension** for VS Code/Cursor, the `metavr` MCP server, and the Meta VR skill set automatically.

Full toolchain, including Unity skills and per-client install instructions: [github.com/meta-quest/agentic-tools](https://github.com/meta-quest/agentic-tools).

With Node.js installed, run the current CLI and configure your AI agent:

```sh
npx -y metavr@latest init
```

Or install the native Meta VR CLI from the public installer:

macOS / Linux:

```sh
curl -fsSL https://developers.meta.com/vr/install-cli/ | sh
```

Windows PowerShell:

```powershell
iwr -useb https://developers.meta.com/vr/install-cli/windows/ | iex
```

After a native install, run `metavr init` to configure your AI agent.

The native CLI runs without Node.js. The checked-in project MCP configurations `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `opencode.jsonc` still launch `npx -y metavr@latest`, so those entries require Node.js. `metavr init` sets up global agent configuration; it does not rewrite these project files.

For a local native override, keep the existing `metavr` entry and other client-specific fields (such as `type`, `enabled`, and `env`, if present). In `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, set `command` to `"metavr"` and `args` to `["mcp", "server"]`. In `opencode.jsonc`, set the entry's `command` array to `["metavr", "mcp", "server"]`. Use the executable on `PATH`, not an absolute host path. Keep the override local; the repository defaults remain `npx -y metavr@latest`.
