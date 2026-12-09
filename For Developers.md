# For Developers

- JDK 25. Set `org.gradle.java.home` in `gradle.properties` to yours.
- Build for the default version with `./gradlew build` (jar in `build/libs`), or for another with `-Pmc=26.2` (jar in `build/26.2/libs`). Per-version values are in `versions/`.
- A few calls that differ between Minecraft versions live in `src/compat`.
- The server (chat, party finder, dashboard) is a Cloudflare Worker in the `server` folder; the creator dashboard is in `dashboard`.
- Licence: MIT. Credits and third-party notices: `CREDITS.md`.

Source: https://github.com/gaelpreixy42-max/.SkyBlock-Better-Safari
