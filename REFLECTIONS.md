# Reflections

## 1. Starting the local chain

I started with `offckb.cmd node`. OffCKB reported that the devnet node was ready on port `8114` and that its RPC proxy was running on port `28114`.

Before this tutorial, I understood devnet as just a network option. Running it locally made the setup clearer: OffCKB gives the app a local CKB chain to work against, so I could create and inspect transactions without using public testnet funds.

Evidence: [`01-offckb-devnet-running.png`](evidence/01-offckb-devnet-running.png)

## 2. Installing the example

`npm.cmd install` added 309 packages. It also reported 17 dependency advisories: 11 low, 5 moderate, and 1 high.

The important point was that the installation had completed. The advisories were not the reason to stop the tutorial. I also avoided running `npm audit fix --force`, because forcing dependency upgrades could change or break the example before I had even tested it.

Evidence: [`02-npm-install-audit-warnings.png`](evidence/02-npm-install-audit-warnings.png)

## 3. Hitting a PowerShell error

My first start command was:

```powershell
NETWORK=devnet npm.cmd start
```

PowerShell treated `NETWORK=devnet` as the name of a command and returned `CommandNotFoundException`. That syntax works in Unix-style shells, but not in PowerShell.

The working version was:

```powershell
$env:NETWORK = 'devnet'
npm.cmd start
```

After that change, Parcel built the app and served it at `http://localhost:1234`.

Evidence: [`03-powershell-network-error.png`](evidence/03-powershell-network-error.png) and [`04-powershell-fix-parcel-running.png`](evidence/04-powershell-fix-parcel-running.png)

## 4. Creating the first DOB on devnet

I uploaded my JPEG through the tutorial UI and selected **Create DOB**. The original image was 51,932 bytes. The transaction was accepted on devnet and returned this hash:

```text
0xf1679bb56cc1e02e6b28ec808c26727433b3045beccdc21de890bae722aa2031
```

I then selected **Check Spore Content**. The app read the live Cell, displayed `contentType: image/jpeg`, converted the returned bytes into an image, and rendered it in the browser.

This was the point where the tutorial clicked for me. The image being shown was not loaded from an external image URL. It came back from the Spore Cell data.

Evidence: [`05-devnet-spore-rendered.png`](evidence/05-devnet-spore-rendered.png)

## 5. Moving to public testnet

I stopped the devnet Parcel process, changed the environment to `testnet`, and restarted the same official app.

The 51,932-byte image that worked on devnet was too large for the capacity available in the testnet account. I reduced it to a 480 by 480 JPEG that was 16,349 bytes. The smaller version created successfully.

That problem taught me more than a smooth transaction would have. On CKB, storing more bytes requires more cell capacity. Image size therefore affects the actual on-chain capacity needed by the object. Compression was not only a front-end performance choice; it changed whether the transaction could be created with the available CKB.

## 6. Verifying the testnet result

The final transaction was:

```text
0x908cb9facbb6b265e9a5c5cd62b11ace1db712c5b76c4483ced69b056b6d9125
```

The explorer showed it in block `22,176,211`. The transaction was 17,358 bytes and paid a fee of `0.00017362 CKB`. Output `#0` was a live Cell with a Spore type script. The tutorial app also read that Cell and rendered the JPEG again.

Using both the app and the explorer mattered. The app proved that the object could be read and used by code. The explorer independently proved that the transaction and Cell existed on public testnet.

Evidence: [`06-testnet-spore-receipt-and-render.png`](evidence/06-testnet-spore-receipt-and-render.png), [`07-testnet-explorer-transaction.png`](evidence/07-testnet-explorer-transaction.png), and [`08-live-spore-cell-type-script.png`](evidence/08-live-spore-cell-type-script.png)

## 7. DOBs compared with NFTs

The main difference I noticed is that the DOB is treated as an on-chain object, not only as a token that points somewhere else. In this example, the image bytes and the MIME type were stored in the Cell data. A common NFT design stores the token on-chain but keeps its metadata or media behind an IPFS or HTTP reference.

That does not mean every NFT uses off-chain media. Fully on-chain NFTs also exist. What stood out in the Spore example was that self-contained content was the normal model: the lock script represented ownership, the type script identified and validated the object, and the Cell data held the content.

I also learned that permanence has a visible cost. Keeping the content on-chain removes dependence on an external host, but larger objects require more capacity. The testnet image-size problem made that trade-off real.

## 8. Use cases I would consider

The strongest use cases to me are objects that should remain small, independently verifiable, and useful without relying on a separate server:

- Game items with their image and fixed attributes stored with the object.
- Certificates or tickets whose visual record and provenance need to remain verifiable.
- Small generative-art programs or compact artwork that should survive even if the original website disappears.
- Digital records connected to physical collectibles.

I would not use this approach blindly for very large media. The capacity lesson suggests using compact assets or on-chain generation where possible, especially for images, audio, or video.

## Final takeaway

The most useful parts of the process were the failures. The PowerShell error taught me to translate commands for the shell I was actually using. The testnet capacity problem showed that CKB's storage model affects design decisions before deployment. Finally, reading the Cell back in the browser showed the practical meaning of a digital object whose content is on-chain rather than referenced by a URL.

