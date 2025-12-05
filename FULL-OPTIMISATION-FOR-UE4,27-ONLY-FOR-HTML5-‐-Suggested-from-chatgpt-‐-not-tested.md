
✅ SAFE TO DISABLE (recommended for HTML5)

These plugins do not work on HTML5 or slow down builds:

Platforms you don’t use

Disable all platforms except HTML5 and Win64:

Android

IOS

Linux

Mac

TVOS

HoloLens

Lumin

Windows Mixed Reality

Magic Leap

OculusVR

SteamVR

OpenXR

NDI

ARKit

ARCore

Augmented Reality

Apple ARKit Face Support

Apple Image Utils

Editor Helpers (not needed for runtime)

You can disable safely:

SpeedTree Importer

Alembic Groom Importer

Geometry Scripting

Editor Scripting Utilities

Modeling Tools Editor Mode

Mesh Painting

DataSmith (ALL → very heavy)

Web Browser (not supported in HTML5)

Online Subsystems you don't use

Disable all if you don’t use them:

OnlineSubsystemSteam

OnlineSubsystemNull

OnlineSubsystemUtils

OnlineSubsystemFacebook

OnlineSubsystemAndroid

OnlineSubsystemGooglePlay

Unneeded Rendering Features

HTML5 is limited. Disable:

Apple ProRes

Backchannel

Apple Image Utils

AudioCapture

OculusAudio

EditorUtilityTools

MediaFrameworkUtilities

MagicLeapMedia

GeometryCache

LiveLink

LiveLinkXR

Composure

PixelStreaming (does NOT work on HTML5)

Texture Processing

Disable if you don’t need:

Paper2D

SkeletalMeshReduction

AnimationSharing

EditableMesh

Asset Manager Editor

🔥 Strongly recommended for HTML5 (turn OFF)

These break HTML5 builds:

Chaos Physics (use PhysX only)

Niagara (too heavy, use Cascade ONLY)

Movie Render Queue

AudioMixer for some platforms

Media Player / Media Framework (not supported)

HTTP Chunk Installer

Mesh Modeling Tools

🧊 Safe plugins to KEEP enabled

These are needed for basic UE operation:

PhysX (default physics for 4.27)

Cascade (old particle system)

UMG (UI)

Slate

WebSockets

WebRTC (if you need HTML5 multiplayer)

InputCore

Messaging

Networking

Sockets

And of course:

HTML5Platform

HTML5Editor (if it exists in your fork)

🛑 Do NOT disable these (engine will crash)

Critical core plugins to leave ON:

Engine

Renderer

Core

InputCore

RHI

ShaderCore

AssetTools

Projects

HTTP

Serialization

Sockets

Networking

PakFile

📌 Want me to make a READY-TO-COPY plugin list?

If you send:

1. Screenshot of your Plugin window

OR

2. Your .uproject plugin section

I will mark exactly:

Green = keep

Red = disable

Yellow = depends on project

And prepare a clean .uproject plugin config for HTML5–safe build.