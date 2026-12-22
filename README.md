# Ownword Local

An Android keyboard you can install without an account. Typing, autocorrect,
prediction, slide to spell, the full-screen keyboard and dictation all run on
the phone, and none of it goes to a server.

**Download:** the newest APK is under [Releases](../../releases/latest).
More about it: https://keyboard.rnsu.net/download#local

## What it does with the network

It makes one download, once, after you say yes: the speech model, Cohere
Transcribe 2.0 Nano (505 MB), from Hugging Face. It checks that file against its
published SHA-256 before using it. Nothing you type or say leaves the phone.

## What it needs

- Android 7.0 or newer.
- For dictation, a processor with int8 matrix instructions: a Snapdragon 8 Gen 1
  or newer, or the like (2022 on). On an older phone it types as well as on any
  other, and tells you it can't dictate.
- Space for the APK (about 70 MB) and the model (505 MB).

## Installing

Download the APK on the phone, let your browser install it, then turn the
keyboard on under Settings > System > Languages & input > On-screen keyboard.
It installs beside Ownword without replacing it, and it's signed with its own key.

Check the file: each release lists the APK's SHA-256.

The model is Apache-2.0, and the CrispASR engine that runs it is MIT.
