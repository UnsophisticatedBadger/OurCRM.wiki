# MLS Integration

## Configure MLS Credentials
Open Settings > MLS to connect OurCRM to your MLS provider's RESO Web API. Before anything is configured, the section shows a "Not Configured" status and a "Set Up MLS" button. Click it to open a guided walkthrough — an introduction explaining what MLS integration does and what you'll need, an Endpoint URL step, a Client ID / Client Secret step, and a Test & Finish step. You can cancel at any point and nothing is saved.

The Endpoint step only accepts a secure `https://` URL — Next stays disabled with a validation message until you enter one. The Credentials step needs both a Client ID and a Client Secret before Next enables.

On the Test & Finish step, "Test Connection" disables itself and shows "Testing…" while it checks the endpoint, then reports "Connected", or "Error" with a description of what went wrong (an invalid credential, or the endpoint being unreachable). Testing is optional — clicking "Finish" saves your credentials whether or not you've tested the connection, and regardless of what the test showed. This lets you save now and troubleshoot the connection later if needed.

Once saved, the Endpoint URL and Client ID are stored in your app settings, and the Client Secret is stored in your operating system's secure credential store (Windows Credential Manager / macOS Keychain) — it's never written to a plain-text file. The MLS settings tab then shows your saved endpoint, Client ID, a masked secret ("••••••••"), a "Reconfigure MLS" button, and a connection status.

That status has four possible readings — Not Configured, Not Tested, Connected, and Error — and it's never carried over between sessions: every time you open OurCRM, a configured connection reads "Not Tested" until you actually click "Test Connection" again, so you can never be shown a stale "Connected" from an earlier session without re-verifying it. Your saved credentials themselves do persist across restarts, though — only the status resets.

To change your credentials later, click "Reconfigure MLS". The walkthrough reopens pre-filled with your saved Endpoint and Client ID, and the Client Secret field shows the masked placeholder. If you click through to Finish without touching that field, your existing secret stays as it is; type a new value and it replaces the old one.
