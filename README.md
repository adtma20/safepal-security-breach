# safepal wallet is safe or not: a straight answer on its security, the 2026 data breach, S1 vs X1 and whether it is worth buying

**Short answer: SafePal is reasonably safe for holding and signing transactions when you buy the right model from the official store and protect your recovery phrase. It is not the right choice if you require fully verifiable, reproducible open-source firmware.** Its hardware has a solid basic security model, and no theft of funds has been traced to a flaw in SafePal’s devices or firmware. The serious 2026 incident exposed customer order information, not wallet keys, but it created a lasting phishing risk for affected buyers.

My practical recommendation is the **SafePal S1 at $49.99 before VAT, duty and shipping**. It is one of the cheapest hardware wallets that signs by QR code, keeping signing completely offline. Choose the S1 Pro for a better body and battery, not for a different signing security model. Choose the X1 only if Bluetooth convenience matters more to you than an air gap.

[👉 Check the official SafePal S1 offer and current checkout price](https://www.safepal.com/store/s1?ref=mjg0mjj)

*Disclosure: links to SafePal on this page are affiliate links. They cost you nothing extra and may earn me a commission. That is why I am also telling you when a more expensive SafePal model is unnecessary and when a competitor would suit you better.*

## SafePal products and current prices

SafePal does **not** sell a monthly or annual wallet subscription. The app and browser extension are free; hardware is a one-time purchase. Store prices below are in US dollars and exclude VAT, import duty and shipping. The purchase links below open SafePal’s official S1 store page because that is the verified destination for this promotion.

| Product | Price and billing | Main difference | Purchase |
| --- | ---: | --- | --- |
| **SafePal S1** | **$49.99**, one time | QR-code signing only; genuinely air-gapped; 1.3-inch colour screen, 320 × 320; 400 mAh battery; ABS/PVC body; D-pad | [ Buy or check the SafePal S1](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| **SafePal X1** | **$69.99**, one time | Bluetooth 5.0 signing; 1.8-inch monochrome screen, 128 × 64; 200 mAh battery; 12-button keypad plus D-pad | [ Open the official SafePal store link](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| **SafePal S1 Pro** | **$89.99**, one time | Same QR-signing principle as S1; aluminium-alloy and tempered-glass body; 500 mAh battery | [ Open the official SafePal store link](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| **SafePal mobile app** | **Free** | Self-custody hot wallet when used alone; works with the hardware models; iOS and Android | [ Check the hardware options on the official store](https://www.safepal.com/store/s1?ref=mjg0mjj) |
| **SafePal browser extension** | **Free** | Chrome, Edge and Firefox; can connect to phone or hardware wallets by QR code or Bluetooth | [ Check the official store options](https://www.safepal.com/store/s1?ref=mjg0mjj) |

SafePal also sells accessories such as the Cypher metal recovery-phrase plate, listed at **$44.99** in October–November 2026. It is optional. Paper stored safely is better than an expensive metal plate left labelled “crypto” in an obvious drawer.

## What SafePal actually protects

SafePal is self-custody. Your coins remain on their blockchains, and control comes from your recovery phrase. The hardware wallet stores the private keys and signs transactions without exposing those keys to your phone.

A PIN protects the device if somebody finds it. Repeated wrong PIN attempts can cause the keys or wallet data to be erased; SafePal’s published security description says its verification mechanism erases the private key after five attempts. The device also includes tamper-response sensors and a self-destruct mechanism. These protections do **not** make the recovery phrase disposable: if the device wipes itself, you can restore the wallet on replacement hardware using that phrase.

SafePal supports standard BIP39 recovery phrases, with 12, 15, 18 or 24 words depending on the wallet setup, plus an optional passphrase. A passphrase adds meaningful protection if your written seed phrase is discovered, but it also creates another secret you can lose. Losing it can make your funds unrecoverable.

The SafePal app without a hardware wallet is a different proposition. It is still non-custodial, but its keys live on your phone, so it is a hot wallet. Buying an S1 is specifically about moving signing keys into a separate device and verifying transactions on that device’s screen.

## The strongest argument for SafePal: the hardware record

No reported theft of customer cryptocurrency has been traced to a vulnerability in a SafePal hardware device or its firmware. That is an important distinction from the 2026 order-data breach, which did not give attackers seed phrases or private keys.

SafePal’s better publicised independent security test came from Kraken Security Labs. Kraken published its findings on **16 February 2021**, following testing that SafePal and other reviews refer to as taking place in 2020. Researchers physically opened and manipulated an S1, used a flash programmer to return it from firmware **v1.0.18 to v1.0.17**, and the device did not detect the downgrade. Kraken also reported getting inside without triggering the expected tamper alarm.

Two facts keep that finding in proportion:

- Kraken **did not extract the seed or steal cryptocurrency**.
- The attack required physical access and specialised handling. It was not a remote attack against an S1 sitting in a drawer.

SafePal disputed parts of Kraken’s broader characterisation, said its core architecture had not been penetrated and released **firmware V1.0.24** with a downgrade patch on **16 February 2021**. Kraken also observed that the main processor appeared to be an Allwinner chip, used external flash and included a separate chip assumed to be the secure element. The secure-chip vendor could not be identified from its markings.

That test is now old, and the downgrade issue was patched. The less comfortable part is transparency: a comprehensive review published in November 2026 found no published independent device test newer than 2021. Absence of a new public break is not evidence that nobody has looked; it is also not the same as fresh, independent verification.

## The secure chip is a plus, with a certification caveat

Current product listings describe the secure element in S1, S1 Pro and X1 as **CC EAL6+**. That refers to a Common Criteria assurance level, not a brand of chip and not a guarantee that every surrounding part of the wallet is secure.

There is a useful detail here that many short reviews miss. SafePal’s older S1 support documentation described **EAL5+**, and a SafePal post dated **6 April 2025** explained a transition from EAL5+ to EAL6+ chips. The same explanation warned that resellers could still be selling EAL5+ units. Consequently, an older package advertising EAL5+ does not automatically mean it is fake, although buying current stock directly from SafePal avoids that uncertainty.

SafePal does not clearly name the secure-chip model and manufacturer. You therefore cannot compare it part-for-part with a named, independently documented chip used by another wallet. The certification claim is meaningful; the lack of a named component and surrounding verification limits what you can independently conclude from it.

## “Partly open source” is the accurate description

This is SafePal’s clearest technical weakness.

SafePal publishes portions of firmware on GitHub under **GPL-3.0**, including interface code, screens and wallet flows, plus a secure-chip wrapper. It has described the X1 as fully open source, which goes further than what an outsider can actually verify.

The code that creates keys, signs transactions and performs core cryptographic work is not fully published. The bootloader, secure-chip code and complete build system are also unavailable. There is no equivalent S1 Pro repository, and the November 2026 review found the published S1 code two versions behind.

More importantly, published code is not enough by itself. Without build instructions and a complete reproducible build chain, nobody can compile it and demonstrate that the resulting binary matches what SafePal ships. WalletScrutiny consequently gives the S1 and X1 a **“no source”** verdict despite the public repositories.

SafePal explained in an August 2025 GitHub reply that it publishes business and security logic rather than the complete build chain. It also said its devices reject self-built or unofficial firmware and that it was evaluating verifiable builds. Refusing unofficial firmware can help prevent unauthorised software from being loaded, but it also means publishing your own modified version does not give you a way to run it on the device.

The mobile app is closed source too. If your standard is “I must be able to audit and rebuild every critical part,” SafePal will not meet it. Trezor is a more natural fit if fully open firmware is your priority. Ledger publishes its apps and operates a bug bounty, though it is not an exact open-source equivalent either. Tangem publishes external audits of its cards and suits buyers who value published audit evidence over a screen-and-QR design.

SafePal did commission a security review relevant to the breach: it said on **30 October 2026** that an audit by **Cure53** found no remaining vulnerabilities in its order systems. That is useful for its store infrastructure. It is not a public audit of S1 or X1 wallet firmware, so the two should not be conflated.

## The 2026 breach: what leaked and what did not

On **16 August 2026**, SafePal disclosed that an authorisation flaw in an order-tracking plug-in on its online store allowed customers to view other customers’ orders.

The exposed information covered approximately **39,798 customers** who placed orders between **2 March 2025 and 11 April 2026**. It included:

- Names
- Email addresses
- Shipping addresses
- Telephone numbers
- Order and purchase details

The long exposure window had an additional explanation beyond the plug-in flaw: a separate configuration error had prevented old order records from being deleted as intended.

SafePal said seed phrases, private keys, wallet passwords, payment card numbers and funds were not affected. There is no evidence in the published account of wallets being emptied through this breach. If you bought a SafePal, your recovery phrase did not become public merely because you appeared in the customer database.

The response timeline deserves criticism. SafePal received an initial report in **early May 2026** and treated it as an isolated issue. A full review began in **July**. Customers had already reported phishing emails and calls, including fake warnings that an X1 needed a firmware update. A seller later offered the information on a cybercrime forum, and SafePal acknowledged awareness of claims that data was being sold. BleepingComputer did not verify the seller’s claim.

SafePal’s subsequent measures included fixing the flaw, hiring an outside security firm, taking down **more than 30 phishing sites**, removing personal data from live servers while retaining an encrypted offline copy for law enforcement, and reducing retention in that system to **90 days**. Those steps reduce future exposure; they cannot undo the fact that affected names and home addresses are already outside SafePal’s control.

The threat did not stop at email. On **12 November 2026**, SafePal warned about physical letters sent to affected customers containing QR codes that led to phishing sites. This is why the breach matters even to someone whose coins remain completely safe: a scammer can combine your real name, home address and purchase history to make an approach look credible.

If you were an affected customer, follow three rules:

1. **Never disclose your recovery phrase, passphrase or PIN.** SafePal says it will never ask for them, regardless of whether the person contacts you by phone, email, social media or letter.
2. **Do not use firmware-update links sent to you.** Start from the official SafePal app or website you navigate to yourself.
3. **Do not buy a replacement wallet because somebody claiming to be support tells you to.** Move funds only for your own reason, after independently verifying what you are doing. Never read your phrase into a website or “verification” tool.

You do not need to abandon a SafePal wallet solely because its order record leaked. You would need to act urgently only if you revealed your recovery phrase, entered it into a phishing site or otherwise allowed somebody else to control it. In that case, move the assets to a newly generated wallet whose phrase was never exposed.

## S1 versus X1: air gap matters, and the X1’s marketing can confuse people

The S1 and S1 Pro exchange unsigned transactions and signatures with your phone through QR codes. The phone uses its camera and screen; the hardware does not need Bluetooth, Wi-Fi or a network connection to sign. USB is used for functions such as charging and firmware updates, not to turn S1 signing into Bluetooth signing.

The practical workflow is simple:

1. The SafePal app builds the transaction.
2. Your hardware wallet scans the transaction QR code.
3. You check the address and amount on the device’s own screen.
4. The hardware signs it internally.
5. Your phone scans the signed QR code and broadcasts the transaction.

That is a genuine air gap for the signing exchange. It is also slightly slower and more fiddly than approving a prompt over Bluetooth. For $49.99, I think the S1’s trade-off is sensible.

The X1 is different. It has **no camera for scanning transaction QR codes**, and transactions pass between it and the SafePal app over Bluetooth. SafePal encrypts that communication using a key agreed during pairing, and you approve with a PIN on the hardware. The Bluetooth link does not give the phone direct access to keys stored in the secure element.

It is still a wireless connection. A review checked SafePal’s pages on **24 November 2026** and found a “100% air-gapped signing” badge on the X1 product page, while SafePal’s own help documentation described the Bluetooth link. SafePal compares its encrypted Bluetooth design with an air gap, but buyers should not confuse the two terms. If an air gap is why you are paying for hardware, buy the S1 or S1 Pro.

The X1’s case is convenience: its keypad makes PIN entry easier than a D-pad, and pairing is quicker. Its compromises are the $20 higher price, Bluetooth attack surface, smaller 200 mAh battery and roughly two hours of quoted continuous use. S1 battery life is quoted at up to 20 days when used for about ten minutes per day, though real life varies with settings and usage.

## A hardware wallet cannot make every transaction obviously safe

SafePal shows the receiving address and amount on the hardware screen. That helps defend against a compromised phone replacing an address after you approve it on a large display.

Complex smart-contract calls are harder. A small screen cannot turn unfamiliar calldata into plain English, and approving a malicious contract permission can drain funds later even though the hardware behaved exactly as designed. Reviews also disagree on how much transaction-simulation documentation is available: recent app-version descriptions mention simulation, while a safety review found no clear documentation for simulation or approval warnings. Do not treat simulation or a device screen as permission to sign things you do not understand.

Good habits matter more than model branding:

- Verify receiving addresses on the hardware screen, especially for large transfers.
- Avoid interacting with unfamiliar links and token approvals from the wallet that holds your long-term savings.
- Use a separate hot wallet for routine dApps and airdrop speculation.
- Keep long-term holdings in a wallet that rarely or never signs contract interactions.

## Fees after purchase: there is no renewal bill

You will not receive a SafePal subscription renewal. Holding cryptocurrency and sending it do not incur a SafePal service fee; normal blockchain network fees still apply.

The extra costs appear when you use services inside the app:

- **Swaps and cross-chain bridges:** SafePal lists a **0.2% charge per order**, in addition to network fees and fees from the third-party provider filling the order.
- **Swapping directly on a DEX through the app’s browser:** a review found no SafePal surcharge, although DEX and network fees apply. Interface availability and routing can change, so check the confirmation quote.
- **Buying or selling crypto for fiat:** third-party providers such as MoonPay set their own fees and exchange rates. SafePal’s terms say providers may pay it a commission. Check the quote, payment method and bank-withdrawal options before confirming; provider availability varies by country and region.
- **Hyperliquid perpetuals through SafePal:** a review reports an additional **0.05%** on top of Hyperliquid’s own fees. Perpetuals are a separate risk decision from buying cold storage and should not influence which hardware wallet you choose.

The hardware purchase itself is straightforward: $49.99, $69.99 or $89.99 before local taxes and possible import charges, with no renewal. Standard shipping was listed as free when buying two or more units in a December 2026 review, but verify that directly in your own cart because destination and promotions can change it.

[👉 See the SafePal S1 price and shipping for your destination](https://www.safepal.com/store/s1?ref=mjg0mjj)

## How SafePal compares with its closest alternatives

Price alone can make SafePal look like an easy winner, so it helps to separate budget, openness and audits.

**Choose SafePal S1 when** you want the lowest-cost QR air-gapped device here and are comfortable relying on SafePal’s closed components. At $49.99, the saving over S1 Pro is $40 with no change to the core QR-signing model. Third-party wallet support is relatively thin, so you should be comfortable using the SafePal app as your main interface. There is no full desktop app and no Bitcoin-only edition.

**Consider Trezor instead when** verifiable open firmware is non-negotiable. You may pay more and get a different signing workflow, but you are buying transparency rather than chasing SafePal’s lowest price.

**Consider Tangem when** you prefer externally audited card-based hardware and do not want a seed phrase displayed as your primary recovery method. Its operating model differs from S1, so read how backup cards work before switching; it is not a drop-in equivalent.

**Consider Ledger when** ecosystem maturity, broader third-party wallet compatibility and its software transparency practices matter more to you than SafePal’s low entry price. Ledger has also had customer-data incidents, so “leaks only happen elsewhere” would be a poor reason to pay more. SafePal’s company-record problems are not unique in the industry, but that does not make this breach harmless.

Independent ratings reflect this mixed picture. A November 2026 Bitcoin.com review scored SafePal **3.4 out of 5 and 5th of eight hardware wallets**. SafetyScorer gave it **72/100, grade B**, on 10 October 2026, with stronger scores for key security and security record and weaker ones for company conduct and transparency. Those scores are editorial judgements, not certifications. Their reasoning is more useful than the headline numbers.

## How to set it up without giving a scammer an opening

A cheap authentic wallet bought safely beats an expensive wallet bought carelessly.

1. **Buy directly from SafePal’s official store or its official Amazon store.** Avoid used, discounted grey-market and “pre-configured” units. The link on this page goes to SafePal’s official domain, with my affiliate reference attached.
2. **Inspect the packaging and initial state.** If the device arrives with an existing wallet, a pre-printed recovery phrase or instructions to enter your phrase on a website, stop and do not use it.
3. **Run SafePal’s device check at first start.** Use the current process offered by the official app rather than instructions from an unsolicited message.
4. **Install the app from the Apple App Store or Google Play.** The App Store listing identifies the seller as **SAFEPAL LTD.** Check the publisher rather than relying on the search result’s position.
5. **Generate the recovery phrase on the hardware device.** Write it down offline. Do not photograph it, store it in cloud notes or email it to yourself.
6. **Keep the backup discreet.** Because buyer home addresses were exposed in 2026, avoid a box or label that advertises “Bitcoin wallet recovery phrase.” Store it where theft and ordinary household discovery are both considered.
7. **Consider an optional passphrase only if you can preserve it safely.** Test that you understand how to restore with it. A forgotten passphrase is functionally different from forgetting a PIN.
8. **Do a small transaction first.** Confirm the receiving address on the hardware screen. Only then move the full amount.
9. **Keep firmware current through official channels.** The latest firmware version is not a safety credential by itself; how and where you obtain it matters just as much.

If you later lose or break the device, buy a replacement, choose the restore option, set a new PIN and enter your recovery words and passphrase if used. Before moving significant funds, confirm that a derived receive address matches the one you expect. The phrase should also work in other wallets supporting compatible BIP39 standards and derivation paths, although asset-specific paths and newer address types can require extra care. SafePal cannot recover funds for you without that phrase, and its support staff should never ask to see it.

## My verdict

**Is SafePal safe or not? For most beginners and mobile-first buyers, the S1 is safe enough to consider and unusually good value—but “safe” here does not mean fully open, independently verifiable or immune from targeted scams.**

The case for buying is strong: private keys stay in a dedicated secure chip, S1 signing is genuinely offline by QR code, transactions can be checked on the device, the price is $49.99, and no cryptocurrency theft has been traced to its device or firmware flaws.

The reasons to hesitate are equally specific: critical signing code and the complete build chain are not public, WalletScrutiny cannot reproduce the shipped firmware, there is no S1 Pro source repository, independent device testing is old, and buyer contact details from nearly 40,000 orders leaked in 2026. You must be willing to live mainly with SafePal’s app and treat post-purchase communications as hostile by default.

If those trade-offs suit you, the S1—not the X1 and not the S1 Pro—is the model I would buy first. It gives you the security feature that matters most for isolation without paying extra for materials or Bluetooth convenience.

[👉 Order the SafePal S1 from the official store and check your final total](https://www.safepal.com/store/s1?ref=mjg0mjj)

If reproducible open-source firmware is a hard requirement, do not talk yourself into SafePal because it is cheap. Spend more on a wallet whose transparency model you actually trust. The best hardware wallet is the one whose compromises you understand before your savings depend on it.
