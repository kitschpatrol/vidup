<!-- title -->

# vidup

<!-- /title -->

<!-- badges -->

[![NPM Package vidup](https://img.shields.io/npm/v/vidup.svg)](https://www.npmjs.com/package/vidup)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/mit)
[![CI](https://github.com/kitschpatrol/vidup/actions/workflows/ci.yml/badge.svg)](https://github.com/kitschpatrol/vidup/actions/workflows/ci.yml)
[![Homebrew](https://img.shields.io/badge/Homebrew-kitschpatrol%2Ftap%2Fvidup-FBB040?logo=homebrew&logoColor=white)](https://github.com/kitschpatrol/homebrew-tap/blob/HEAD/Formula/vidup.rb)

<!-- /badges -->

<!-- short-description -->

**Synchronize a local directory of video files to remote streaming services.**

<!-- /short-description -->

> [!WARNING]
> This tool was built in haste and has been tested only against a relatively narrow use-case. If you use it, please review the docs, invoke with care, and make sure you have local copies of your remote videos and metadata.

## Overview

Vidup is a CLI tool and Node library to automate one-way synchronization of local video files to remote video streaming CDN services.

It checks for differences between your local and remote videos, and automatically creates, updates, or deletes videos on the remote service so that it exactly mirrors the contents of a local directory.

Currently, only Bunny.net's [Bunny Stream](https://bunny.net/stream/) service is supported as a sync target. Adding support additional platforms like [Mux](https://www.mux.com) and [Cloudflare Stream](https://www.cloudflare.com/products/cloudflare-stream/) wouldn't be too tricky.

## Getting started

<!-- dependencies -->

### Dependencies

- [Node.js](https://nodejs.org/) 24.16.0 or newer (specifically `^24.16.0 || >=26.3.0`)

<!-- /dependencies -->

The exported APIs are ESM-only. Vidup is implemented in TypeScript and bundles type definitions.

A [Bunny Stream](https://bunny.net/stream/) account, API key, and library ID are required.

<!-- install -->

### Installation

There are several ways to install vidup depending on how you're planning to use it:

#### CLI

Run it once without installing:

```sh
npx vidup
```

Or install it globally with Homebrew:

```sh
brew install kitschpatrol/tap/vidup
```

Or install it globally with npm:

```sh
npm install --global vidup
```

#### Library

Add it to your project to import the TypeScript API. This also puts the `vidup` CLI on your project's path:

```sh
npm install vidup
```

<!-- /install -->

## Usage

Vidup treats local videos' file names as keys, and will look for a file with the same name / title on the remote streaming service.

Any video files present in the local folder that aren't matched to a video on the remote service will be uploaded.

If you change the name of a local video file, the remote video with the previous name will be deleted, and a new remote video (with a new GUID) will be created.

Vidup tracks the content hash of each local video. If you replace a local video file with another of the same name, the change in content will be detected and the remote video will be updated.
(_Note that this is currently equivalent to deleting / creating a new remote video since Bunny.net doesn't support in-place video updates. The GUID will change, so you'll need to update any embeds accordingly._)

Any videos present on the remote service that aren't matched to a video file in the local folder **will be deleted from the remote service**.

### CLI usage

<!-- cli-help -->

#### Commands

##### Command: `vidup`

Run a vidup command.

This section lists top-level commands for `vidup`.

If no command is provided, `vidup sync` is run by default.

Usage:

```txt
vidup [command]
```

| Command | Argument                  | Description                                                                                                                                                                                                             |
| ------- | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sync`  | `<directory>` `[options]` | Synchronize a remote video streaming service to mirror the contents of a local directory. Warning: This command will irrevocably delete remote videos that are not present in the local directory. _(Default command.)_ |

_See the sections below for more information on each subcommand._

##### Subcommand: `vidup sync`

Synchronize a remote video streaming service to mirror the contents of a local directory. Warning: This command will irrevocably delete remote videos that are not present in the local directory.

Usage:

```txt
vidup sync <directory> [options]
```

| Positional Argument | Description                                                           | Type     |
| ------------------- | --------------------------------------------------------------------- | -------- |
| `directory`         | The path to the local directory of video files to sync. _(Required.)_ | `string` |

| Option              | Description                                                                                                                               | Type                             | Default |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- | ------- |
| `--service`<br>`-s` | Streaming service / platform to sync local video files to. Only the Bunny.net streaming CDN is supported at this time.                    | `"bunny"` `"mux"` `"cloudflare"` |         |
| `--key`             | Streaming service API access key.                                                                                                         | `string`                         |         |
| `--library`         | Streaming service library ID.                                                                                                             | `string`                         |         |
| `--strip-metadata`  | Remove all metadata from the video files before uploading them to the streaming service. Warning: This will modify local videos in-place. | `boolean`                        | `false` |
| `--dry-run`<br>`-d` | Perform a dry run without making any changes. Useful for testing and debugging. Pairs well with the `--json` command.                     | `boolean`                        | `false` |
| `--json`            | Output the sync report as JSON.                                                                                                           | `boolean`                        | `false` |
| `--verbose`         | Enable verbose logging. All verbose logs are prefixed with their log level and are printed to `stderr` for ease of redirection.           | `boolean`                        | `false` |
| `--help`<br>`-h`    | Show help                                                                                                                                 | `boolean`                        |         |
| `--version`<br>`-v` | Show version number                                                                                                                       | `boolean`                        |         |

<!-- /cli-help -->

#### CLI Examples

**Synchronize video files in the current folder to Bunny Stream:**

```sh
vidup . --service bunny --key <BUNNY_API_KEY> --library <BUNNY_LIBRARY_ID>
```

Large uploads can take some time. Upon completion, a report summarizing the actions taken is printed to stdout:

```sh
None: an-already-uploaded-video.mov
Create: a-new-video.mov
Update: a-changed-video.mp4
Delete: a-remote-only-video.mp4
```

**Perform a non-executive dry run and get the synchronization plan report as JSON:**

```sh
vidup . --json --dry-run --service bunny --key <BUNNY_API_KEY> --library <BUNNY_LIBRARY_ID>
```

The JSON version of the output provides some extra info.

### Library usage

#### API

Vidup's functionality is also provided in module form for use in TypeScript or JavaScript Node projects.

The library exports `syncVideoInDirectory`, which takes an options argument mirroring the arguments available via the command line and returns an object reporting the synchronization steps performed:

```ts
async function syncVideoInDirectory(
  directory: string,
  options: {
    credentials: {
      key: string
      library: string
    }
    dryRun?: boolean // Defaults to false
    service: Service
  },
): Promise<SyncReport>
```

A `stripVideoMetadataInDirectory` function is also exported, which will remove metadata from all videos in the target directory. It returns a list of video filepaths with metadata:

```ts
async function stripVideoMetadataInDirectory(
  directory: string,
  options?: {
    dryRun?: boolean // Defaults to false
  },
): Promise<string[]>
```

#### API Examples

```ts
import { syncVideoInDirectory } from 'vidup'

const syncReport = await syncVideoInDirectory(process.cwd(), {
  credentials: {
    key: BUNNY_API_KEY,
    library: BUNNY_LIBRARY_ID,
  },
  service: 'bunny',
})

console.log(JSON.stringify(syncReport, undefined, 2))
```

#### Logging

Vidup logs progress at the `debug` level and problems at the `warn` and `error` levels via [lognow](https://github.com/kitschpatrol/lognow). By default, only warnings and errors are shown. To see everything, or to route the library's logs into your own logging system, inject a logger:

```ts
import { setLogger } from 'vidup'

// Send all library logs to the console
setLogger(console)

// Or pass any LogLayer instance
```

Call `setLogger()` with no argument to silence the library entirely.

## Background

### Motivation

Video streaming providers have slow and clunky web UIs. I'd rather not maintain the remote collection by hand. The web these days makes Finder.app feel like a CRUD tour-de-force.

## The future

- [ ] Add [Cosmiconfig](https://github.com/cosmiconfig/cosmiconfig)
- [ ] Synchronize thumbnails and other metadata
- [ ] Remote collection / folder support
- [ ] Mux support
- [ ] Cloudflare Stream support
- [ ] Support for additional streaming services

## Maintainers

[kitschpatrol](https://github.com/kitschpatrol)

## Acknowledgments

Thanks to [@dan-online](https://github.com/dan-online) for his super-helpful [bunnycdn-stream](https://github.com/dan-online/bunnycdn-stream) library.

<!-- footer -->

## Contributing

[Issues](https://github.com/kitschpatrol/vidup/issues) are welcome and appreciated.

Please open an issue to discuss changes before submitting a pull request. Unsolicited PRs are unlikely to be merged.

This repository uses [ksc](https://github.com/kitschpatrol/shared-config) to handle linting and formatting with the usual tools, plus [mdat](https://github.com/kitschpatrol/mdat) for readme placeholder expansion, [chagent](https://github.com/kitschpatrol/chagent) to maintain the [changelog](changelog.md), and [brewpub](https://github.com/kitschpatrol/brewpub) to publish the Homebrew formula.

## License

[MIT](license.txt) © [Eric Mika](https://ericmika.com)

<!-- /footer -->
