# skyview

A web page that shows the newest satellite picture of wherever you are, and says how old it is.
The server is one program written in [Blood](https://github.com/anomalyco/blood). It needs no
API keys and no database.

![Cape Town from Sentinel-2, 18 hours old](docs/sentinel.jpg)

![New York at night from GOES-East, 32 minutes old](docs/goes.jpg)

## Which picture you get

The first of these that exists for your location:

1. **Sentinel-2** (10 m pixels), if the last pass was under 24 hours ago and isn't solid white
   cloud or snow.
2. **VIIRS Day/Night Band**, if it is dark and the pass is from this same night.
3. **The weather satellite with the best view**: GOES-East, GOES-West, Meteosat, Meteosat Indian
   Ocean or Himawari. These send a picture every 10 to 15 minutes.
4. **Any other VIIRS pass** under 24 hours old. This is what covers the polar regions.
5. If nothing is that fresh, the newest there is, labelled as old.

You can also pick a satellite yourself, zoom, search for a town or type coordinates.

## Run it

You need:

- Linux x86-64 (2013 or newer CPU, x86-64-v3), Linux arm64 or an Apple silicon Mac. It has only
  been run on Linux x86-64.
- Clang 16 or newer (`sudo apt install clang` on Ubuntu 24.04).
- Blood **0.0.19**. Blood changes quickly before 1.0, so use this exact version:

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh
less install.sh
sh install.sh --version 0.0.19
export PATH="$HOME/.blood/bin:$PATH"
```

If you already have another Blood version, run `blood toolchain install 0.0.19` instead.
`package.blood` selects it for this project.

Then build and start it:

```sh
git clone https://github.com/skysplatwoomy/skyview.git
cd skyview
blood pkg fetch
blood check && blood test
mkdir -p dist
blood build skyview.main --release -o dist/skyview
./dist/skyview
```

Open <http://127.0.0.1:8650/>. Set `SKYVIEW_PORT` to use another port. The server listens only on
127.0.0.1, so nothing outside your machine can reach it until you add a tunnel. Browsers share a
location only with `https://` pages and localhost. The tunnel provides the https.

## Put it online

Install [cloudflared](https://github.com/cloudflare/cloudflared/releases/latest) first. On Linux
x86-64:

```sh
mkdir -p ~/.local/bin
curl -fsSL -o ~/.local/bin/cloudflared \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64
chmod +x ~/.local/bin/cloudflared
```

### Try it in one minute

With the server running, in a second terminal:

```sh
~/.local/bin/cloudflared tunnel --protocol http2 --url http://127.0.0.1:8650
```

It prints an `https://….trycloudflare.com` address that anyone can open. No account is needed. The
address changes every time cloudflared starts. A new one can take a minute to resolve.

### Keep it running (Linux with systemd)

```sh
install -Dm755 dist/skyview ~/.local/bin/skyview
mkdir -p ~/.config/systemd/user
cp deploy/skyview.service deploy/skyview-quick-tunnel.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now skyview skyview-quick-tunnel
loginctl enable-linger            # keep running after you log out, and start at boot

journalctl --user -u skyview-quick-tunnel -o cat | grep -o 'https://[a-z0-9-]*\.trycloudflare\.com' | tail -1
```

### Use a permanent address

This needs a free Cloudflare account with a domain on it. Replace `sky.example.com`:

```sh
cloudflared tunnel login
cloudflared tunnel create skyview
cloudflared tunnel route dns skyview sky.example.com

cp deploy/skyview.service deploy/skyview-tunnel.service ~/.config/systemd/user/
systemctl --user disable --now skyview-quick-tunnel   # if you set it up earlier
systemctl --user daemon-reload
systemctl --user enable --now skyview skyview-tunnel
```

`cloudflared` keeps its credentials in `~/.cloudflared`. Never commit that folder.

If you change `SKYVIEW_PORT`, change the port in the tunnel's service file too.

### Update, watch and stop

```sh
git pull && blood build skyview.main --release -o dist/skyview
install -Dm755 dist/skyview ~/.local/bin/skyview && systemctl --user restart skyview
journalctl --user -u skyview -f
systemctl --user disable --now skyview skyview-quick-tunnel skyview-tunnel
```

Restarting `skyview` alone keeps the tunnel, so its address stays the same.

## Addresses

| Address | Returns |
|---|---|
| `/` | The page |
| `/latest.jpg?lat=51.50&lon=-0.12` | The picture, as a 1280 × 1280 JPEG |
| `/outlines.png?lat=51.50&lon=-0.12&span=900` | Matching coastlines, transparent |
| `/places?q=Cambridge` | Town search, as JSON |

`/latest.jpg` also takes `source` (`sentinel`, `viirs-night`, `viirs-day`, `goes-east`,
`goes-west`, `meteosat`, `meteosat-io`, `himawari`) and `span`, the width in km. Its `X-View`
header is JSON with the satellite, the time taken and what else is available.

## Good to know

- **Privacy.** The page rounds your location to 0.01°, about 1 km, before sending it. The server
  keeps it only in a short-lived memory cache and never logs it. Rounded coordinates and town
  searches do go to the services below, from the server's address, not the visitor's.
- **Security.** Blood's TLS and cryptography are pre-alpha and unaudited. Here they only fetch
  public images and data. Visitors' connections are handled by Cloudflare. There is no login:
  anyone with the address can use the site.
- **Load.** Six pictures are drawn at once and 32 requests can be in progress. Past that, visitors
  get a 503 and can retry.
- **City lights** in GOES and Meteosat night pictures are a fixed background. Their clouds are
  live. VIIRS shows the real lights.
- **Age.** A daily VIIRS picture can combine several passes. It is dated by the earliest one, so
  it is never older than the page says.

## Files

| File | Does |
|---|---|
| `main.blood` | Server, addresses and worker pool |
| `catalog.blood` | Finds each satellite's newest picture and ranks them |
| `render.blood` | Fetches, checks and draws a picture |
| `cog.blood` | Reads Sentinel-2 GeoTIFF tiles over HTTP and reprojects them |
| `geo.blood` | Map projections, sun height, satellite viewing angle |
| `cache.blood` | Memory cache and outgoing requests |
| `page.blood` | The web page |
| `deploy/` | systemd services |

## Data

- Contains modified Copernicus Sentinel data, found through
  [Earth Search](https://earth-search.aws.element84.com/v1) by Element 84.
- GOES, Himawari and VIIRS imagery and coastlines from
  [NASA GIBS](https://nasa-gibs.github.io/gibs-api-docs/),
  part of NASA ESDIS. Pass times from NASA CMR.
- Contains modified [EUMETSAT](https://view.eumetsat.int) Meteosat data.
- Town search by [Open-Meteo](https://open-meteo.com), using GeoNames.

Each has its own terms. Check them before you run this for a lot of people or commercially.

## License

The code is under the [MIT License](LICENSE). The satellite pictures, including those in `docs/`,
stay under their providers' terms.
