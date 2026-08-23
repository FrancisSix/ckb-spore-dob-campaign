# CKB DOB Campaign

Submission for the Nervos CKB **Create a DOB** campaign. The app creates an image Spore, reads the resulting live Cell, and renders its image bytes in the browser.

## Quick review

1. Open the [testnet transaction](https://pudge.explorer.nervos.org/transaction/0x908cb9facbb6b265e9a5c5cd62b11ace1db712c5b76c4483ced69b056b6d9125).
2. Check the [testnet receipt and browser render](evidence/06-testnet-spore-receipt-and-render.png).
3. Check the [explorer transaction record](evidence/07-testnet-explorer-transaction.png).
4. Check the [live Cell's Spore type script](evidence/08-live-spore-cell-type-script.png).
5. Read the [step-by-step reflections](REFLECTIONS.md).

## Campaign requirements

| Requirement | Proof |
| --- | --- |
| Deploy an image DOB with Spore SDK | Devnet and public-testnet transactions were completed. |
| Render the image from the digital object | The app read `image/jpeg` bytes from the live Cell and rendered them in the browser. |
| Run on testnet | Transaction `0x908c...d9125` was committed in testnet block `22,176,211`. |

## Testnet record

- Transaction: [`0x908cb9facbb6b265e9a5c5cd62b11ace1db712c5b76c4483ced69b056b6d9125`](https://pudge.explorer.nervos.org/transaction/0x908cb9facbb6b265e9a5c5cd62b11ace1db712c5b76c4483ced69b056b6d9125)
- Block: `22,176,211`
- Spore Cell: output `#0`, live
- Content type: `image/jpeg`
- Image payload: `16,349` bytes
- Transaction size: `17,358` bytes
- Fee: `0.00017362 CKB`

The complete values are also available in [`proof.json`](proof.json).

## Run the app

Requirements:

- Node.js 20 or newer
- OffCKB 0.4.0 or newer

Install the app:

```powershell
Set-Location .\app
npm.cmd ci
```

For local devnet, start OffCKB in another terminal:

```powershell
offckb.cmd node
```

List the local devnet accounts in another terminal:

```powershell
offckb.cmd accounts
```

Then start the app:

```powershell
$env:NETWORK = 'devnet'
npm.cmd start
```

Open `http://localhost:1234`, paste one of the devnet account keys into the private-key field, upload `..\assets\ckb-dob-campaign.jpg`, select **Create DOB**, and select **Check Spore Content** after the transaction is accepted.

For public testnet, stop Parcel with `Ctrl+C` and restart it:

```powershell
$env:NETWORK = 'testnet'
npm.cmd start
```

A funded testnet account is required. Do not commit or share its private key.

## Repository layout

```text
.
|-- app/             Official Create a DOB example source
|-- assets/          Image used for the testnet Spore
|-- evidence/        Curated screenshots
|-- EVIDENCE.md      Screenshot index
|-- REFLECTIONS.md   Actual process and lessons learned
|-- proof.json       Transaction and Cell values
`-- README.md        Reviewer guide and run instructions
```

The UI and tutorial logic come from the official example. The hardcoded public devnet key was cleared so the repository does not ship with a key-shaped default value.

Sources:

- [OffCKB quick start](https://docs.nervos.org/docs/getting-started/quick-start)
- [Create a DOB tutorial](https://docs.nervos.org/docs/dapp/create-dob)
