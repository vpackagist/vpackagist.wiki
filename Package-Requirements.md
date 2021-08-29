The goal of these requirements is to ensure that the applications hosted on VPackagist are safe to use and integrate well in the desktop experience.

## Licença

All content hosted on VPackagist must allow legal redistribution, and the license must be correctly specified in the app's appdata file. 

## Application ID

Each application should have a unique application ID, following the standard reverse-DNS schema.

## Repository layout

The manifest must be at the top level and named after the application ID with the extension .json.

## Stable releases, reproducible builds

VPackagist only hosts stable application releases, and not development snapshots. Manifests should therefore refer to tarballs or git tags and not the tip of a branch.

When building from a git tag, both the tag name and the commit id should be specified, like so:

```
   "tag": "1.0.4",
   "commit": "cdfb19b90587bc0c44404fae30c139f9ec1cca5c"
```

This ensures that the build is reproducible, since tag can change their values over time. A commit can also be specified without a tag, however tag names are encouraged as they are better for readability.

Accessing the network is not allowed during the build process, to download extra files, everything that an app requires must be included within the manifest. There is a community provided set of tools to make this easier for some projects (such as npm) that would traditionally want to access the network.
