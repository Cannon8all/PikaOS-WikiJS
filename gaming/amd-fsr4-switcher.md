# AMD FSR4 Switcher - Upscaling for AMD GPUs {#amd-fsr4-switcher---upscaling-for-amd-gpus}

> ⚠️ **Note:** FSR 4 support depends on your Proton version and game compatibility. Not all games support FSR 4, and the feature requires a compatible AMD GPU. Check [ProtonDB](https://www.protondb.com) for individual game compatibility.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Setup Steps {#setup-steps}

1. Close Steam completely
2. Open ProtonPlus and install either:

- Latest Proton-EM
- Proton CachyOS
- Proton GE

3. Set your game to use the Proton version you installed
4. Add the following to your game's Steam launch options:

```bash
fsr4_on %command%
```

5. Launch your game

> 💡 **Note:** Some supported games will display the FSR version (e.g., in Monster Hunter Wilds), while others won't show this information.

![FSR version displayed in Monster Hunter Wilds](/fsr4.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Compatibility {#compatibility}

> 💡 **Important:** FSR 4 overrides require the game to already support FSR 3.1.

If your game doesn't natively support FSR 3.1, you can use [OptiScaler](https://github.com/optiscaler/OptiScaler):

1. Install OptiScaler into your game directory from: [OptiScaler](https://github.com/optiscaler/OptiScaler)
2. Use the same fsr4_on launch command as described above

</div>
