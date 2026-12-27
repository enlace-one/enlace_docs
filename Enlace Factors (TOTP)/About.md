# Enlace Factors

Enlace Factors allows for easy access to Multi-Factor Authentication (MFA) Time-based One-Time Password Tokens across your devices while storing them securely - Encrypted using your password just like a password manager would. 

Easily register by scanning the QR code in the the current tab (using the browser extension), in a file, or with your camera.

Enlace Factors has support for the standard Time-based One-Time Password (TOTP) format as well as limited support for Okta Verify's QR code format.

## Why not Use My Password Manager?

If your password manager has both your passwords and your MFA, then that is one single point of failure. If it is compromised, and there have been plenty of vulnerabilities in password managers that could compromise it, then the attacker has instant access to your accounts.

If you use your password manager for just your passwords and Enlace Factors for your TOTP, then in makes it more difficult for attackers to get access to your accounts. 

Just be sure that your Enlace Factors password/TOTP are not both stored in your password manager and vice versa. 

Finally, use a different secure storage location (a physical safe, another password manager) for recovery codes. 

## Get the App

[Install the Browser Extension](https://chromewebstore.google.com/detail/enlace-factors/gkagbinmanpfoeojghjdgkaobmjogcfp)

[Visit the Website](https://factors.enlace.one/)

## Browser Extension Usability

The extension is one of the best features of Enlace Factors due to the easy set up and use of codes.

You can configure a keyboard shortcut so you can automatically enter the code matching the active tab to get you into your account as quickly as possible. 

## Security

Your TOTPs are encrypted with your master key and a unique salt for each one before being sent to be stored in AWS. 

Your master key is based on your password, salted with a unique account level salt and each TOTP has its own unique salt that is used for it's record key. 

The app uses AES-GCM for authenticated encryption, with PBKDF2-HMAC-SHA-256 and HKDF-SHA-256 for key derivation. These algorithms are considered secure as of 2026. 

### Extra Security for Critical TOTPs

You have the option on each TOTP to require an extra PIN code to be entered before accessing it. The PIN code is only kept in memory, and disappears with the app or tab closes. This is used in a second layer of encryption for those specific TOTPs. 