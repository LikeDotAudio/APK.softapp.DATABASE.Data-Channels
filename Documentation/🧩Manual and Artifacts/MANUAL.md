# DATABASE.Data-Channels manual

## Purpose

This repository is retired. It holds a pointer only. It has no program and no launcher tile.

## Before you start

The screen that this repository opened is now the Devices screen of the Scanalyzer. You need the APK.audio operating system to open it.

## Install and start

There is nothing to install and nothing to start.

## Operate

1. Open the APK.audio operating system.
2. Open the display **Scanalyzer Devices**.
3. Do not look for a tile in this folder.

## Screen

This repository has no screen. The picture shows the tracked files and the recent history.

![Output of the commands git ls-files and git log in this repository](../📸Shots/repository.png)

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| No "Data Channels Router" tile | The manifest was removed on 2026-10-30. | Open **Scanalyzer Devices**. |
| You need the old manifest | It is in the history only. | Run `git show 2ee3e07` in this repository. |

## Limits

- No code routes data channels.
- No program publishes or reads the topic `apkos/scanalyzer/channels`.
