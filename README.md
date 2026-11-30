# Vaultwarden hosting: managed from $11/mo or a $1.99 VPS — how much server you actually need, and what breaks first

Vaultwarden hosting costs either roughly $11 to €49 a month for a managed instance, or as little as $1.99 a month for a VPS you administer yourself. The software is the same in both cases. What differs is who applies the security patches, who checks that backups actually restore, and who gets paged when the vault stops loading.

A quick rule before the details: one or two people who are comfortable with SSH should buy the smallest VPS that fits and put the saved money into a second backup location. A team sharing collections across departments, or anyone who cannot be the on-call person for a password manager, should pay someone else to run it.

Below: BageVM's full current plan list, the real resource floor for Vaultwarden, the four setup steps that catch first-timers, and what a backup schedule has to look like before it counts.

## Quick pick: which of these three situations are you in

> - **Just you, or you and a partner, and you can follow a README.** A 1 vCPU / 1 GB box is enough. BageVM's Los Angeles TINY is **$1.99/month** for 1 vCPU, 1 GB RAM, 10 GB SSD and 1 TB of transfer.
> - **A small team wants shared collections and nobody wants to run a server.** Managed starts around **$11/month** (Elestio) and reaches **€49/month** for a dedicated instance with 1 CPU and 2 GB RAM (StellarHosted Standard).
> - **The vault has to sit inside the EU.** BageVM's pricing page currently lists Los Angeles and Hong Kong, so an Amsterdam or German host is the better fit.

👉 [Check BageVM's current VPS plans and monthly prices](https://www.bagevm.com/aff.php?aff=71)

## BageVM's full VPS lineup and prices

BageVM sells unmanaged VPS instances, not a Vaultwarden-specific product. You get the server, the OS and the network; installing Vaultwarden, putting TLS in front of it and scheduling backups is your job. The pricing page bundles CPU, RAM, storage and transfer into one monthly figure, with four tiers in each of two locations.

| Plan | Location | vCPU / RAM / SSD | Transfer | Price (USD) | Order |
| --- | --- | --- | --- | --- | --- |
| TINY | Los Angeles | 1 / 1 GB / 10 GB | 1 TB | **$1.99/mo** | [ Order](https://www.bagevm.com/aff.php?aff=71) |
| STARTER | Los Angeles | 2 / 2 GB / 20 GB | 2 TB | $3.99/mo | [ Order](https://www.bagevm.com/aff.php?aff=71) |
| MEDIUM | Los Angeles | 2 / 4 GB / 30 GB | 5 TB | $5.99/mo | [ Order](https://www.bagevm.com/aff.php?aff=71) |
| LARGE | Los Angeles | 4 / 8 GB / 50 GB | 10 TB | $10.99/mo | [ Order](https://www.bagevm.com/aff.php?aff=71) |
| TINY | Hong Kong | 1 / 1 GB / 10 GB | 1 TB | $2.99/mo | [ Order](https://www.bagevm.com/aff.php?aff=71) |
| STARTER | Hong Kong | 2 / 2 GB / 20 GB | 2 TB | $5.99/mo | [ Order](https://www.bagevm.com/aff.php?aff=71) |
| MEDIUM | Hong Kong | 2 / 4 GB / 30 GB | 5 TB | $8.99/mo | [ Order](https://www.bagevm.com/aff.php?aff=71) |
| LARGE | Hong Kong | 4 / 8 GB / 50 GB | 10 TB | $15.99/mo | [ Order](https://www.bagevm.com/aff.php?aff=71) |

All prices are USD, billed monthly, and the page does not publish an annual rate. Two things the page says about itself, worth knowing before you budget: prices "may not be updated in time due to adjustment," so confirm the figure in the cart before paying. There is also a separate Singapore store page that lists plans from $3.99/month (1 vCPU, 1 GB, 10 GB, 2 TB) up to $25.99/month (4 vCPU, 4 GB, 40 GB, 20 TB), all showing zero availability when checked, so treat Singapore as out of stock rather than as an option to plan around.

Hardware is the only thing in the table. No managed patching, no monitoring, no backup service, no application SLA. That is the trade you are making at these prices.

## How much server does Vaultwarden actually need?

Less than most hosting pages imply. Vaultwarden is an unofficial Bitwarden server implementation written in Rust, and it ships as a single service backed by SQLite. The Railway deployment template, for instance, runs `vaultwarden/server:latest` as one service with a `/data` volume and no external database or cache (template version label v1.35.7 as of April 2026).

Two hosting pages disagree about the floor, and the disagreement is instructive:

- LightNode's install template asks for **at least 4 GB RAM**, suggests starting with 2 vCPU and 50 GB, and then states plainly that these are "template requirements and suggestions, not the upstream software minimum."
- NairoCloud's FAQ puts the current minimum profile at **1 vCPU, 1 GB RAM and 10 GB storage**, while the specs block on that same page says 2 cores, 4 GB RAM and 60 GB NVMe. Both numbers cannot be right, and the page does not reconcile them.

The honest reading: the vault data itself is small, and 1 GB of RAM runs a personal instance. That gigabyte is shared with the OS, a TLS-terminating reverse proxy, and whatever the package manager does during an update, which is why hosts that have to support strangers pad the number upward. If you are the only user, or you plus one other person, the $1.99 TINY is the correct purchase and the 8 GB LARGE is not. Step up to 2 to 4 GB when you are hosting a team of a few dozen, keeping large attachment libraries, or co-locating other services on the same box. Attachments, not passwords, are what makes a vault grow.

👉 [Compare BageVM's Los Angeles and Hong Kong tiers before picking a size](https://www.bagevm.com/aff.php?aff=71)

## Four things that trip people up on a self-hosted install

**1. Public signup is off.** You cannot create the first account from the login page. LightNode's documentation is explicit: read the generated admin token from the root-only credential file over SSH, open the administration panel through the documented method, and invite your user from there. Plan for that step, and pick your own master password at the invitation, not a temporary one you forget to change.

**2. The web vault needs a trusted HTTPS origin.** Browsers treat `localhost` as a secure context, which is why an SSH tunnel to port 80 or 443 on the box works for the first look. A public URL does not get that exemption: put a real certificate and a correctly configured domain in place before you use the web vault in production. The mobile and desktop apps are more forgiving, which is why people discover this problem only when they open a browser.

**3. Persistent storage is not a backup.** A volume survives a reboot. It does not survive a bad `rm`, a corrupted SQLite file, or a provider incident. LightNode says this outright, and it is the single most expensive misunderstanding in self-hosting: back up the data directory **and** the keys, separately, and read the upgrade notes before each version bump.

**4. A forgotten master password is gone.** Vaultwarden.com states that the vault is encrypted on your device before it reaches the server and the master password is never sent to or stored there, so neither the host nor its infrastructure provider can decrypt anything. Backups restore data. They do not restore a password nobody remembers. Keep the master password and the admin token somewhere outside the system they protect.

## What "backups are handled" should mean

The operator of Vaultwarden.com publishes its own standard, and it is a reasonable yardstick even if you never pay them anything. Before a recent migration the service took encrypted backups twice a day; it now takes them **every hour**, cutting the worst-case loss from about 12 hours of changes to roughly one. Backups are encrypted on the server before they leave it, a rolling history is kept instead of a single latest copy, and the copies live outside the data center hosting the vault.

That last part is the one people skip. The 2021 OVH fire in France destroyed an entire data center and took millions of sites offline, which is the example Vaultwarden.com cites for its own rule: backups sitting next to the thing they protect are not much use. If your VPS provider only sells you snapshots, you have a copy in the same building as the original. It protects you from your own mistake, not from your provider's bad day.

A workable self-hosted schedule: a nightly dump of `/data` pushed to object storage on a different provider, at least three generations retained, and a restore into a throwaway VM once a quarter to prove the archive opens. If a day of lost passwords is unacceptable, run it every few hours instead of nightly. The cost is a cron job and a few cents of storage.

## Where the vault physically sits

Vaultwarden.com moved its vault to a Hetzner Cloud server in Falkenstein, Germany in September 2026 for two reasons. One is operational: a cloud server can be live-migrated to another physical machine during hardware maintenance, which Hetzner says normally causes less than a second of disruption while keeping the IP address and network settings. The other is legal: Germany sits inside the EU's GDPR framework, and Hetzner states that Falkenstein and Nuremberg fall under German jurisdiction, so legal requests are handled under German law.

The location does not change who can read your vault. Encryption happens on your device, so the host stores ciphertext. What location changes is latency, which regulator has a say, and whether your own compliance obligations allow the data to be there at all.

BageVM's pricing page currently shows Los Angeles and Hong Kong. If you need EU data residency on paper, that is a genuine mismatch and you should look at a European host rather than talk yourself into it. If you are a individual or a small company holding the only keys, the US or Hong Kong location mainly affects round-trip time to your devices and whose courts can order the provider to hand over encrypted blobs.

## Managed vs self-hosted, side by side

|  | Managed (Elestio, StellarHosted) | Self-hosted VPS (BageVM, LightNode) |
| --- | --- | --- |
| Entry price | $11/mo at Elestio; €49/mo for StellarHosted Standard (1 CPU, 2 GB, 25 GB) | $1.99/mo (BageVM LA TINY) to $13.70/mo (LightNode 4 GB template) |
| What you get | Patches, TLS, monitoring, off-site backups, support | A server and an OS. Everything above is yours |
| Backups | Daily to redundant off-site storage (StellarHosted); automated (Elestio) | Your script, your storage, your restore test |
| Uptime promise | StellarHosted: 99.9% on the application, with compensation | Server uptime only. The app is your responsibility |
| Users | StellarHosted plans have no user cap; limits are the instance resources | Capped by the RAM you bought |
| Tax treatment | StellarHosted prices exclude VAT; Paddle calculates it at checkout by country and VAT number | Depends on the VPS seller |
| Leaving | StellarHosted offers full export, no lock-in; Elestio says you can migrate any time | The data is already on your disk |

A few more verified details if you are pricing managed options seriously. StellarHosted runs a 14-day trial without payment details, discounts annual prepayment by 17%, and charges €25/month for each extra CPU-and-2 GB block or each extra 100 GB of storage. Elestio's entry plan advertises unlimited usage and a fixed monthly price covering compute, storage, bandwidth and maintenance. Neither publishes a per-user fee, which is what makes them comparable to a $2 VPS at all once a team is involved.

## FAQ

**Does Vaultwarden work with the official Bitwarden apps?**
Yes. It is an independent, community-maintained implementation compatible with the official clients. Features aimed mainly at large organizations, such as single sign-on and directory sync, are explicitly not a development priority, so do not migrate expecting them.

**Can I move to another host later?**
The data is a directory plus a SQLite database, so yes. Back it up, restore it on the new machine, point DNS at the new IP, reissue the certificate. The migration work is DNS and TLS, not the vault.

**Is the $1.99 plan too small?**
For one or two users, no. Watch memory during OS updates and if you add a reverse proxy plus other services to the same box. Move to 2 or 4 GB when you are hosting a team or co-locating.

**How often should backups run?**
Hourly is what the reference implementation does. Daily is the practical floor for self-hosting, and only counts if the copy leaves your provider.

## Pick by profile

- **One or two users, comfortable with a terminal:** BageVM Los Angeles TINY at $1.99/month, a nightly off-provider backup, and a password manager entry for the admin token.
- **A team of 5 to 30 sharing collections:** the 2 vCPU / 4 GB MEDIUM at $5.99 (Los Angeles) or $8.99 (Hong Kong). Skip the 8 GB tier unless you are running other workloads on the same box.
- **You want the EU on paper, or you want someone else to be on call:** a managed plan in Amsterdam or Germany, and expect to pay €49/month or more for it.

Two things to settle before you order. Check the cart total against the pricing page, because the page warns that listed prices can lag behind adjustments. And decide where the off-provider backup will live before you migrate, not the week after, since that decision is the one that determines whether your vault survives a bad night.

👉 [See BageVM's current VPS plans and start with the smallest one that fits](https://www.bagevm.com/aff.php?aff=71)
