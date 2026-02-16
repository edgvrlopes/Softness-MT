# Softness-MT (MacType Profile)

A **MacType** profile focused on a smoother (“soft”) font rendering style, while keeping good readability.

## How to use

1. Install **MacType**
2. Copy `Softness-MT.ini` into your MacType profile folder (usually something like):
   - `C:\Program Files\MacType\ini\`
   - or wherever you installed MacType

3. Open the MacType Wizard / configurator
4. Select the **Softness-MT** profile
5. Apply and restart your apps (or reboot Windows if needed)

## Files

- `Softness-MT.ini`

## Notes

- This profile uses `HookChildProcesses=1`, so it tends to apply to more applications.
- If any app has issues, you can add it to the `[exclude]` section.

## License

Feel free to use, modify, and share.
