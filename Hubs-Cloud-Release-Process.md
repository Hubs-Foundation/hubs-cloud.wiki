### Reticulum Builder

Servers running Hubs Cloud are subscribed to pull updates from the reticulum Builder (run by Mozilla): 

https://bldr.reticulum.io

The `reticulum`, `hubs`, and `spoke` packages from CI are published to this builder. You can see the latest hubs package, for example, here: https://bldr.reticulum.io/#/pkgs/mozillareality/hubs/latest

The process to push updates to Hubs Cloud servers is simply promoting packages to the proper channel(s).

### Channels

For `hubs` and `spoke`, the following channels are used:

- `polycosm-unstable` - Channel for Hubs Cloud servers deployed during the beta period
- `polycosm-stable` - Channel Hubs Cloud servers deployed after launch

For `reticulum` and `janus-gateway`:

- `polycosm-unstable-a` - Channel for Hubs Cloud servers deployed during the beta period
- `polycosm-stable-a` - Channel Hubs Cloud servers deployed after launch

Note that the default channel of `unstable` is unused by Hubs Cloud servers: all deployed bits to Hubs Cloud servers need to be promoted to one or more of the above channels to be pushed.

### Release Process

Here's the current proposed lifecycle for Hubs Cloud updates:

- Continuous delivery to hubs.mozilla.com allows us to test and verify upcoming changes
- Some time after changes have been live on hubs.mozilla.com, it's time to do an unstable release.
  - To do so, promote the relevant packages to the `polycosm-unstable`/`polycosm-unstable-a` channels.
    - These likely should be packages that have been deployed 'in the wild' on hubs.mozilla.com for some time.
  - Test your changes on an unstable-bound stack
    - You should be able to test the unstable packages you've deployed at our test stack: https://quackstack.net 
- After things look good on `unstable` channels, perhaps after a few days, then promote to stable.
  - First, open PRs for the relevant `polycosm` branches in git. You will need to cross-reference the master commit being released. Use this as an opportunity to review the changes in whole that will be deployed. The `polycosm` branches in git are assumed to point to the latest stable release of Hubs Cloud server software.
    - Note the `polycosm` branch is just a convenience for reviewing changes or for 3rd parties who are maintaining forks. This branch is *not* used or needed for releasing updates to Hubs Cloud.
  - Review the release checklist: https://github.com/mozilla/hubs-ops/wiki/Polycosm-release-checklist
  - Merge the PRs once you've completed reviewing the changes + release checklist.
  - Promote the relevant packages to `polycosm-stable`/`polycosm-stable-a` to release the code. Note that this 'trigger pull' affects all 3rd party Hubs Cloud servers, so it's important at this point to be *very* confident in the changes. Particularly scenarios where a package would not 'come online' would be catastrophic if promoted here.

Note that promoting `hubs` and `spoke` will be zero-downtime, whereas promoting `reticulum` will incur some brief (~1 minute) downtime. As such, it's advisable to perform stable releases of `reticulum` during off-hours. (This is the reason for the unique channel name, so one day we may be able to offer multiple release channels of `stable` for reticulum that update at different times.)

### Performing Package Promotions

In the release process above there are steps where you need to promote packages. The easiest way to do this is via the `hab` or [`bio`](https://github.com/biome-sh/biome/releases/download/bio-0.88.0/bio) command line tool.

First, you should go to the mozilla 1password and save the "Reticulum Biome Builder Promotion Token" into a file eg `/hab/cache/keys/mozillareality-reticulum.token`.

Then run the following commands:
```
export HAB_BLDR_URL="https://dev-builder-alb.reticulum.io"
export HAB_AUTH_TOKEN=$(cat /hab/cache/keys/mozillareality-reticulum.token)
hab pkg promote <package identifier> <channel>
```

The last command for an unstable release of hubs would be something like: `hab pkg promote mozillareality/hubs/1.0.0/20200220155504 polycosm-unstable` . You can get the full package names from https://bldr.reticulum.io (and cross check with the build channel to determine which commit it is.)