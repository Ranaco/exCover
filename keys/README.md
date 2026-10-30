# Release signing

`excover-release.jks` (alias `excover`) signs exCover's release builds.

SHA-256: `26:0E:98:5F:C5:C1:81:72:D9:49:D3:58:C3:72:B9:B0:8E:B5:02:39:3D:A6:C9:83:9D:AE:F1:86:B3:E3:61:85`

To sign on a new machine, copy the properties to the project root, where the build looks for them:

```bash
cp keys/keystore.properties keystore.properties
```
