# Contributing to OpenIPC

These rules apply to every OpenIPC repository and to everyone who changes one: people, AI
assistants, and people working with an AI assistant.

A repository can add its own rules in `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md` or its pull
request template. Read those too. Where they are stricter or more specific, follow them.

By taking part you agree to the [Code of Conduct][coc].

## Before you start

1. Search the open **and closed** issues and pull requests. Someone may have tried it already.
2. Check that you are in the right repository. The table below covers the common cases.
3. For a large change, open an issue first and describe what you want to do.

| What you are changing                                       | Where it goes                    |
| ----------------------------------------------------------- | -------------------------------- |
| Shared packages, root filesystem, SoC board configurations  | [firmware][firmware]             |
| Support for one specific retail camera model                | [builder][builder]               |
| Kernel source, kernel patches, device trees                 | [linux][linux]                   |
| Bootloader                                                  | [u-boot][u-boot]                 |
| HiSilicon sensor drivers and open SDK code                  | [openhisilicon][openhisilicon]   |
| SigmaStar sensor drivers                                    | [sensors][sensors]               |
| Hardware probing, identification and bring-up tools         | [ipctool][ipctool]               |
| Majestic streamer: video, audio, ONVIF                      | [majestic][majestic]             |
| Camera web interface                                        | [majestic-webui][majestic-webui] |
| The openipc.org website                                     | [website][website]               |
| Documentation, device notes, how-tos                        | [wiki][wiki]                     |

## Security issues

Do not open a public issue or pull request for an unfixed vulnerability. Report it privately, as
described in the [security policy][security].

## Pull requests

- **One change per pull request.** The diff does what the title says and nothing else.
- **Describe the problem first.** Name the symptom and the boards that show it. "Improves
  stability" is not a symptom.
- **Say what you tested, and on what.** For anything that changes how a camera behaves, give the
  SoC, the board, and the output before and after. Paste the output itself, not a description of it.
- **Not tested on a camera?** Say so plainly and open the pull request as a draft.
- **Keep your board out of shared files.** A sensor name, GPIO number or address that is right for
  your camera is wrong for the others.
- **Fix a problem where it lives.** Do not work around a bug in one OpenIPC repository by patching
  another.
- **Write code, comments and commit messages in English.** Issues can be in any language, but paste
  logs untranslated.

Many of these cameras are installed where nobody can easily reach them. A bad change is often
discovered only after it has been written to flash. That is why we ask for evidence.

## What we cannot accept

- Anything you do not have the right to share, including source code, documents or SDK parts
  received under an NDA.
- Binaries extracted from a manufacturer's firmware, or any binary that nobody can rebuild or trace
  to its source.
- Passwords, tokens, private keys, or personal data. Check logs and flash dumps before you attach
  them: they can contain Wi-Fi passwords, serial numbers and MAC addresses.
- Changes that remove or bypass the Majestic license acceptance in an image that includes Majestic.

By contributing, you agree that your work is released under the license of the repository you are
contributing to.

## Working with AI assistants

You may use AI tools. The person who opens the pull request is responsible for every line in it,
must understand the change, and must be able to answer questions about it.

If you are an AI assistant, these rules are for you:

- **Read the repository's own instructions first**, `CLAUDE.md` or `AGENTS.md`, then this file.
- **Never invent evidence.** Do not claim a test, a log, a measurement or a board that you did not
  observe. Do not tick a checklist item that nobody has checked.
- **Do not guess hardware facts.** Registers, GPIO numbers, flash layouts and sensor settings need a
  source. If you have none, say that the value is unknown.
- **Never accept a license for someone.** Accepting the Majestic EULA is up to the camera's owner.
  Do not type `I agree`, tick the box, or send the acceptance request.
- **Ask before anything that is hard to undo**: flashing a camera, erasing flash, changing
  bootloader variables, force-pushing, deleting branches or releases.
- **Stay inside the task.** Do not reformat, rename or "clean up" code that the task does not touch.
- **Do not add AI-assistant footers** to commit messages or pull request descriptions.
- **Do not send unsolicited bulk pull requests or issues** across repositories.

## Review

Automated checks and AI reviewers can comment on a pull request. Their comments are advice: fix what
is right, and explain briefly why you disagree with the rest. A human maintainer makes the final
decision to merge.

A closed pull request is often a good change in the wrong repository. If you are told where it
belongs, please open it there.

## Questions

Ask in the [community chats][community]. For a bug, open an issue in the repository it concerns.
We accept issues for official OpenIPC builds only, not for third-party ones.

[coc]: https://github.com/OpenIPC/.github/blob/HEAD/CODE_OF_CONDUCT.md
[security]: https://github.com/OpenIPC/.github/blob/HEAD/SECURITY.md
[community]: https://openipc.org/community
[firmware]: https://github.com/OpenIPC/firmware
[builder]: https://github.com/OpenIPC/builder
[linux]: https://github.com/OpenIPC/linux
[u-boot]: https://github.com/OpenIPC/u-boot
[openhisilicon]: https://github.com/OpenIPC/openhisilicon
[sensors]: https://github.com/OpenIPC/sensors
[ipctool]: https://github.com/OpenIPC/ipctool
[majestic]: https://github.com/OpenIPC/majestic
[majestic-webui]: https://github.com/OpenIPC/majestic-webui
[website]: https://github.com/OpenIPC/website
[wiki]: https://github.com/OpenIPC/wiki
