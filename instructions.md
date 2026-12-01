[![Open in ChatGPT][chatgpt-badge]][chatgpt-setup]

[chatgpt-badge]: https://img.shields.io/badge/Open%20%20in-ChatGPT-10A37F?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyBmaWxsPSJ3aGl0ZSIgdmlld0JveD0iMCAwIDI0IDI0IiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPjxwYXRoIGQ9Ik0yMi4yODEgOS44MjFhNS45ODUgNS45ODUgMCAwIDAtLjUxNi00LjkxIDYuMDQ2IDYuMDQ2IDAgMCAwLTYuNTEtMi45QTYuMDY1IDYuMDY1IDAgMCAwIDQuOTgyLjQxOCA1Ljk4MiA1Ljk4MiAwIDAgMCAzLjk5OCA2Ljk0IDYuMDQ2IDYuMDQ2IDAgMCAwIDEuODkgMTMuMjNhNS45ODUgNS45ODUgMCAwIDAgLjUxNiA0LjkxIDYuMDQ2IDYuMDQ2IDAgMCAwIDYuNTEgMi45IDYuMDY1IDYuMDY1IDAgMCAwIDQuOTgyIDIuNDA4IDUuOTgyIDUuOTgyIDAgMCAwIDUuNzA2LTQuMjE2IDYuMDQ2IDYuMDQ2IDAgMCAwIDMuOTk4LTYuMjlhNS45ODUgNS45ODUgMCAwIDAtMS4zMi00LjY2M3ptLTkuMDIyIDEyLjYwOGExLjQ4IDEuNDggMCAwIDEtMi44NjQtLjAyN2wtLjAwMy0zLjU3Ni0zLjA5NyAxLjc4OGExLjQ4IDEuNDggMCAwIDEtMS40OC0yLjU2NGwzLjA5Ny0xLjc4OC0zLjA5Ny0xLjc4OGExLjQ4IDEuNDggMCAwIDEgMS40OC0yLjU2NGwzLjA5NyAxLjc4OFY2LjM1NWExLjQ4IDEuNDggMCAwIDEgMi45NiAwdjMuNTc2bDMuMDk3LTEuNzg4YTEuNDggMS40OCAwIDAgMSAxLjQ4IDIuNTY0bC0zLjA5NyAxLjc4OCAzLjA5NyAxLjc4OGExLjQ4IDEuNDggMCAwIDEtMS40OCAyLjU2NGwtMy4wOTctMS43ODh2My41NzZ6Ii8+PC9zdmc+
[chatgpt-setup]: https://chatgpt.com/?q=I+want+to+add+my+PureGym+QR+code+to+Apple+Wallet.+Guide+me+through+https:%2F%2Fgithub.com%2Fnewmanfr%2Fpuregym-apple-wallet.+Read+the+llms.txt+first,+then+instructions.md.+Guide+me+one+step+at+a+time+and+wait+for+my+confirmation+before+proceeding.+The+project+is+unofficial+but+verified+to+work,+and+the+Wallet+pass+automatically+refreshes+every+24+hours.&utm_source=chatgpt.com


[![Join Discord](https://img.shields.io/badge/Join%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://dsc.gg/newmanserver)

PureGym Apple Wallet – Installation Instructions

Follow these steps in order. Do not skip steps.

Step 1 – Install both shortcuts

First, install both Apple Shortcuts:

1. Start Here Shortcut: https://www.icloud.com/shortcuts/c4154ba1cc92422fa786cd3f5f4622cd
2. Generate PureGym Shortcut: https://www.icloud.com/shortcuts/34798c1cc630400c8f663fc0fef22db9

You should now have both shortcuts in your Shortcuts app.

Step 2 – Get your WalletWallet API key

1. Visit https://www.walletwallet.dev
2. Create a free account.
3. Open your dashboard.
4. Find your API key.
5. Copy your API key.

IMPORTANT: Treat your API key like a password. Never share it publicly.

Step 3 – Run Start Here

This step must be completed before configuring Generate PureGym.

1. Open the Shortcuts app.
2. Find and run Start Here.
3. When prompted, enter your WalletWallet API key.
4. Wait for the shortcut to finish.
5. It will create your initial WalletWallet pass.
6. A WalletWallet webpage will open.
7. Select Add to Wallet.
8. Tap Add to add the pass to Apple Wallet.

IMPORTANT: Your pass will initially display a placeholder QR code. This is expected. Your actual PureGym membership QR code will be added in a later step.

Step 4 – Configure Generate PureGym

Now configure your PureGym login details.

1. Open the Shortcuts app.
2. Find Generate PureGym.
3. Tap it to edit it.
4. Find the Email text field near the beginning of the shortcut.
5. Replace Email with your PureGym account email address.
6. Find the PIN text field.
7. Replace PIN with your PureGym membership PIN.

Step 5 – Generate your actual PureGym QR code

1. Open Generate PureGym.
2. Press the play button to run it.
3. Wait for the shortcut to finish.
4. Open Apple Wallet.
5. Your PureGym membership QR code should now appear on your pass.

You can now use your Apple Wallet pass to enter PureGym.

Step 6 – Automatic updates

Your membership QR code needs to refresh regularly.

The automatic updater is configured to run daily at midnight.

Make sure the relevant time-of-day automation is enabled in Shortcuts and set to run automatically.

Step 7 – Test everything

1. Run Generate PureGym manually.
2. Wait for it to finish.
3. Open Apple Wallet.
4. Check that your QR code is present.
5. Check that the QR code updates successfully.

Your pass should now refresh automatically each day.

Troubleshooting

Problem	What to try
API key incorrect	Check your WalletWallet API key.
Email or PIN incorrect	Check your PureGym login details.
Pass not found	Check that Start Here completed successfully and saved the Pass Number.
Pass has a placeholder QR code	Run Generate PureGym.
Pass does not update	Check your API key, Pass Number and internet connection.
Automation does not run	Check your daily automation settings.

⸻

This is an unofficial community project and is not affiliated with or endorsed by PureGym.

WalletWallet pricing and API limits may change. Check its website for current terms.
