# Winter Oaks

A copse of bare oaks at dusk, grown and moved by a few simple rules. Every visit grows a new one.

Deployed on [rupertmckay.com](https://rupertmckay.com/winter-oaks/)

![Bare oaks in black against a blue evening sky](preview.png)

## How it works

**Growing.** The trees grow together, year by year. Buds collect light, each tree shares its energy among them, strong buds grow towards the light, new growth shades what is below, and branches that gather too little light are shed. The shape of each crown is whatever survives.

**Moving.** Each tree is thousands of stiff pieces joined end to end. Every joint is a damped spring, stiffer where the wood is thicker. Wind pushes each piece according to its speed relative to that piece, and all the joints are solved together, so a moving twig pulls on its branch. The finest twigs are drawn but not simulated.

The physics runs in a web worker and the drawing in WebGL 2.

## Running it

It is a single HTML file with no build step. Open `index.html` in a browser.

## Credit

The growth model follows Pałubicki et al., [Self-organizing tree models for image synthesis](https://www.algorithmicbotany.org/papers/selforg.sig2009.html), 2009.
