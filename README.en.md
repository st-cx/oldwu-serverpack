# Old_Wu_java server resource pack

[简体中文](./README.md) | **English**

Give every cat on a **Minecraft Java Edition 1.21.6** server red eyes, Lao Wu’s voice clips and a new hiss. Players who load the pack also see custom angry and heart particles.

[Download the resource pack ZIP](https://github.com/st-cx/oldwu-serverpack/releases/download/v1.0.0/old_wu_java_serverpack.zip) · [v1.0.0 release notes](https://github.com/st-cx/oldwu-serverpack/releases/tag/v1.0.0)

## Set up your server

1. Open `server.properties`. If either setting below already exists, back up its value before replacing it.
2. Copy both lines into the file. The URL and SHA-1 checksum belong to the same **v1.0.0** ZIP.

```properties
resource-pack=https://github.com/st-cx/oldwu-serverpack/releases/download/v1.0.0/old_wu_java_serverpack.zip
resource-pack-sha1=9ffab50f18b942f886463f3b2ae41d3ca980d5a0
```

Save the file and restart the server. Rejoin with a 1.21.6 client, accept the server resource pack and find a cat to check its appearance and sounds.

If you repack the ZIP and host it yourself, update both the URL and the checksum. To switch back, restore the previous settings and restart the server.

## What changes

| Vanilla asset | Replacement |
| --- | --- |
| All 12 cat skins | Angry cats with red eyes |
| Cat hiss, hurt, death, purr and ambient sounds | Lao Wu’s voice clips and hisses |
| Angry and heart particles | `maomao` and `recovery` textures, respectively |

Minecraft shares particle textures across effects, so the new textures may also appear elsewhere in the game.
