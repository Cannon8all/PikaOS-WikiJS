# Falcon - Performance Optimization Utility {#falcon---performance-optimization-utility}

---

Falcon is a lightweight command-line utility designed to optimize game performance on Linux systems.

It works by managing CPU core affinity and system power profiles when launching applications.

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Features {#features}

- Automatically detects and assigns optimal CPU cores
- Manages power profiles for better performance
- Supports AMD CPU preferred core detection
- Configurable core selection strategies
- Custom core assignment options

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Usage {#usage}

When used in Steam game cmd line options:

```bash
falcon %command%
```

When used from the terminal:

```bash
falcon apptolaunch
```

If you have environment variables to set put them in front:

```bash
PROTON_LOG=1 falcon %command%
```

If you want to chainload other apps (e.g. MangoHud) they go after:

```bash
falcon mangohud %command%
```

If you want to use it in Heroic launcher, check the configuration below.

![Falcon setup in the Heroic launcher](/heroic.png)

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Configuration {#configuration}

The configuration file is stored at ` ~/.config/falcon/config.json`

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Configuration options {#configuration-options}

```jsonc
{
  "force_lscpu": false,          // Force using lscpu instead of AMD detection
  "thread_count": 16,            // Number of threads to use
  "override_thread_count": false, // Override automatic thread count detection
  "enable_performance_mode": true, // Enable performance power profile
  "disable_taskset": false,       // Disable CPU core pinning
  "custom_taskset": "",          // Custom core list (e.g., "0,1,2,3")
  "lscpu_core_strategy": "HighestFreq" // Core selection strategy: "HighestFreq" or "Sequential"
}
```


</div>

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Core Selection Strategies {#core-selection-strategies}

**HighestFreq:** Selects cores with the highest frequency capability (default)

**Sequential:** Selects cores in sequential order

</div>


</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## AMD-Specific Features {#amd-specific-features}

On AMD systems, Falcon automatically detects what cores the system prefers, this could be ones with higher frequency or ones with extra cache.

For non-AMD systems or when force_lscpu is true, it falls back to lscpu for core frequency detection and uses that to rank the cores instead.

<div style="background:#21252c; border:1px solid #3a4049; border-radius:8px; padding:10px 14px; margin:12px 0;">

### Thread Count Defaults {#thread-count-defaults}

When override_thread_count is false, Falcon uses these defaults for AMD CPUs:

- 32 thread CPU: 16 threads
- 24 thread CPU: 12 threads
- 16 thread CPU: 8 threads
- Other: Uses all available threads

For Intel CPUs if the CPU has P and E cores then Falcon will put the process on the P cores.

</div>


</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Requirements {#requirements}

- A Linux system
- powerprofilesctl for power profile management
- taskset for CPU affinity management

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## How It Works {#how-it-works}

1. Loads configuration from ` ~/.config/falcon/config.json`
2. Detects available CPU cores and their frequencies/preference
3. Selects optimal cores based on configuration
4. Sets power profile to performance mode (if enabled)
5. Launches the specified command with CPU affinity set to selected cores

</div>

<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Source {#source}

Falcon is written in the [Zig](https://ziglang.org/) programming language and the source can be found on our [git here](https://git.pika-os.com/general-packages/falcon/src/branch/main/falcon).

</div>
