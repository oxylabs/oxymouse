<h1 align="center">
        🐭 Oxy® Mouse
    </h1>
    <p align="center">
        <p align="center">Generate mouse movements with Python & different algorithms</p>
    </p>

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/79-OxyMouse.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=oxymouse&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxymouse&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxymouse&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxymouse&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What is OxyMouse?](#what-is-oxymouse)
- [Installation](#installation)
- [Usage](#usage)
- [Supported Algorithms](#supported-algorithms)
- [Contributing](#contributing)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is OxyMouse?

OxyMouse is a Python library for generating mouse movements. It is designed to work with any browser control library that supports 2D moving of the mouse cursor.

Instead of jumping the cursor straight to its target, it returns the coordinates in between — a curve with acceleration, overshoot and small corrections — and leaves the moving itself to your automation stack. The `examples/` folder replays the same coordinates through Playwright and Selenium; anything that can move a cursor in two dimensions, pyautogui or a driver of your own included, works the same way.

Four algorithms are included — Bezier, Gaussian, Perlin and a custom `oxy` path — with helpers for random movement, movement between two known points, and scrolling. `visualize.py` plots any of them in a window, so you can see the shape before wiring it into a script.

## Installation

```bash
pip install oxymouse
```

## Usage

Specify `algorithm` an algorithm.

Supported algorithms:

`bezier`, `gaussian`, `perlin`, 'oxy'

```python

from oxymouse import OxyMouse

mouse = OxyMouse(algorithm="bezier")
movements = mouse.generate_random_coordinates(viewport_width=1920, viewport_height=1080)
```

#### generate_random_coordinates

This method will generate random coordinates based on your viewport width and viewport height.

#### generate_coordinates

This method will generate random coordinates from a given 2D point to another 2D point.

You can use this to generate movements to a button.

For example:

- get button coordinates
- get current mouse coordinates
- generate movements from current mouse coordinates to button coordinates

```python
from oxymouse import OxyMouse

mouse = OxyMouse(algorithm="bezier")
movements = mouse.generate_coordinates(from_x=400, from_y=500, to_x=1000, to_y=1200)
```

#### generate_scroll_coordinates

This method will generate random coordinates for scrolling.

```python
from oxymouse import OxyMouse

mouse = OxyMouse(algorithm="bezier")
movements = mouse.generate_scroll_coordinates()
```

## Supported Algorithms

### Bezier

The Bezier algorithm generates mouse movements using the Bezier curve.
Perfect for moving to click a button

![bezier.png](https://raw.githubusercontent.com/oxylabs/OxyMouse/master/imgs/bezier.png)

### Gaussian

The Gaussian algorithm generates mouse movements using the Gaussian distribution.
Perfect for simulating human-like mouse movements

![gaussian.png](https://raw.githubusercontent.com/oxylabs/OxyMouse/master/imgs/gaussian.png)

### Perlin

The Perlin algorithm generates mouse movements using the Perlin noise.
Perfect for simulating human-like mouse movements

![perlin.png](https://raw.githubusercontent.com/oxylabs/OxyMouse/master/imgs/perlin.png)

### OxyMouse

Custom algorithm that generates mouse movements using a custom algorithm.

![oxy.png](https://raw.githubusercontent.com/oxylabs/OxyMouse/master/imgs/oxy.png)

### Testing

You can easily test generated mouse movements visually with specific algorithm.

Use the CLI to test the generated mouse movements.

For example, to test the generated mouse movements with the `Bezier` algorithm and `generate_coordinates` function.

```bash
python3 visualize.py bezier gc
```

You will see the generated mouse movements in a window. Similar in the examples above.

Other function names:
```
function_names_to_function_map = {
    "gc": "generate_coordinates",
    "grc": "generate_random_coordinates",
    "gsc": "generate_scroll_coordinates",
}
```

## Contributing

Contributions are welcome! For feature requests and bug reports please submit an issue!

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Moving to a known element | `generate_coordinates()` from the current position to a button |
| Idle movement | `generate_random_coordinates()` across the viewport |
| Scrolling a page | `generate_scroll_coordinates()` for a vertical path |
| Choosing a shape | `bezier`, `gaussian`, `perlin` and `oxy` from the same API |
| Inspecting a path | `python3 visualize.py bezier gc` to draw the generated movement |
| Driving any automation library | Coordinates returned as plain data, for Playwright, Selenium or pyautogui |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS, SOCKS5 over TCP and UDP, and HTTP/3 over MASQUE, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.95% success rate on residential traffic, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Does OxyMouse control the mouse itself?

No. It returns a list of coordinates. Feeding them to a browser or desktop automation library is your code's job, which is what keeps it compatible with every one of them.

### Which algorithm should I pick?

Bezier for a clean path to a specific target, Gaussian or Perlin for wandering movement with more variation, and `oxy` for the custom curve. Run the visualiser on each before deciding.

### What are the requirements?

Python and `pip install oxymouse`. The visualiser needs a display to draw the window; the generation functions themselves have no such requirement and run anywhere.

### Does it work with Playwright and Selenium?

Yes — anything that can move a cursor to an (x, y) position. Iterate over the generated coordinates and call that library's own move function for each one.

### Where does this fit with Oxylabs products?

It is an open-source utility, free to use on its own. For the access side of browser automation — residential exit nodes, session control and protocol support — see [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=oxymouse&groupid=877) and [Agent Browser](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=oxymouse&groupid=877).

## Learn more

- [oxymouse on PyPI](https://pypi.org/project/oxymouse/) — the published package
- [Agent Browser](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=oxymouse&groupid=877) — managed browser sessions, and its [documentation](https://developers.oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=oxymouse&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=oxymouse&groupid=877) — the exit nodes behind browser automation
- [OxyParser](https://github.com/oxylabs/OxyParser) — the other open-source tool in this organisation
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=oxymouse&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxymouse&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
