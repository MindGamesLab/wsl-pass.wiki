# WSL2-pass

Add WSL2 clipboard support to `pass` by calling PowerShell Win32 process.

During install, WSL2 environment is detected by looking for the existance of the `WSLENV` env.
Make sure to preserve your current environment with the `-E` option of `sudo`, otherwise WSL2 custom clip function won't be provisioned.

```
sudo -E make install
```