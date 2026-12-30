<div style="background:#262a31; border:1px solid #3a4049; border-radius:10px; padding:14px 18px 16px; margin:14px 0;">

## Configuration Changes {#configuration-changes}

- fish configured to source /etc/profile
- All desktop environments configured with mouse acceleration off by default.
- All desktop environments configured with Papirus icon theme and a yellow color scheme.
- mutter VRR and fractional scaling support enabled by default.
- mutter check-alive-timeout increased.
- i915 module with `options i915 enable_guc=3`
- amdgpu module with ci and si support

```
options amdgpu si_support=1
options amdgpu cik_support=1
options radeon si_support=0
options radeon cik_support=0
blacklist radeon
```

---

- nvidia module with

```
options nvidia-drm modeset=1 fbdev=1
options nvidia NVreg_UsePageAttributeTable=1
options nvidia NVreg_RegistryDwords="OverrideMaxPerf=0x1"
options nvidia NVreg_PreserveVideoMemoryAllocations=1
options nvidia NVreg_RegistryDwords=EnableBrightnessControl=1
options nvidia NVreg_EnableS0ixPowerManagement=1
options nvidia NVreg_EnableGpuFirmware=0
```

</div>
