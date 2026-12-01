# BuyVM Anycast: what it really costs, how many VPS you need, and the setup steps most tutorials get wrong (plans and prices included)

BuyVM's Anycast is free. The bill comes from the servers behind it: an Anycast IP only routes to a machine you own in that region, and the current documentation requires a KVM slice in all four BuyVM locations (Las Vegas, New York, Miami and Luxembourg). DDoS protection on the Anycast IP is a separate **$5.00/month per IP**.

What follows is the cost math with both price lists the site publishes, the four-step Stallion setup, and the two configuration rules that decide whether your Anycast IP comes up at all. There's also one detail that has quietly broken the official cost estimate: the Anycast product page still tells you to buy three VPS, while the wiki and the panel guide both require four.

> **Quick pick:** multi-region traffic (HTTP, DNS, game servers, VoIP) → the smallest KVM slice in each location plus one free Anycast IP. Audience in a single country → one slice, skip Anycast entirely.
> 👉 [Check current BuyVM KVM slice plans and pricing](https://my.frantech.ca/aff.php?aff=7343)

## BuyVM KVM slice plans at a glance

| Plan | RAM | Published price | Billing | Order |
| --- | --- | --- | --- | --- |
| SLICE 512 | 512 MB | $24.00/yr on the slice page; the store has shown $3.00/mo | Annual or monthly | [Order SLICE 512](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 1024 | 1 GB | $3.50/mo on the slice page; $5.00/mo in the store | Monthly | [Order SLICE 1024](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 2048 | 2 GB | $7.00/mo on the slice page; $10.00/mo in the store | Monthly | [Order SLICE 2048](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 4096 | 4 GB | $15.00/mo on the slice page | Monthly | [Order SLICE 4096](https://my.frantech.ca/aff.php?aff=7343) |

Two price lists exist and they don't match. The KVM slice page and the order store have quoted different numbers for the same tier, and the store shows regional pricing that the slice page doesn't reflect. The store figure is the one that hits your card, so read it at checkout rather than trusting the table above. Stock moves as well: a location showing sold out today can be back tomorrow, which matters a lot when your build needs one slice in every region.

## How much does BuyVM Anycast actually cost?

The routing feature is free, and the Anycast IP addresses themselves are free. You pay for the footprint: one VPS per location, multiplied out.

The Anycast product page still says "Your total cost will be three VPS purchases" and lists three points of presence: Las Vegas, Piscataway (New Jersey) and Luxembourg. The wiki and the Stallion control panel guide both state you must have a VPS in **all four** locations, Miami included, and the wiki's own routing examples send South American visitors to Miami. Budget for four, and treat the three-VPS line on the product page as older copy that never caught up with the Miami build-out.

Run the arithmetic with the smallest slice, since the docs confirm Anycast "works even with our popular 128MB annual plans" and "DOES work on our popular 512MB monthly plans":

- Four SLICE 512 instances at the slice page's $24.00/year: **$96/year** for the whole Anycast footprint, IPs included.
- The same four boxes at the store's $3.00/month Las Vegas figure: **$144/year**.
- Add DDoS protection on the Anycast IP: **$5.00/month per IP**, so $60/year on top.

Up to five Anycast IPs can be self-assigned per account and you only need one, so there's no per-IP charge beyond the DDoS option. If you want redundancy, the docs suggest ordering additional services in each location and enabling **IP failover**, so the Anycast IP moves automatically during maintenance. That doubles the server count in whatever region you're protecting.

## Before you start: you need a VPS in every location

This is the requirement that kills most attempts. The wiki puts it plainly: Anycast requires a KVM slice in all four BuyVM locations. Not "ideally", not "for best results".

Where your visitors land:

- Europe → Luxembourg
- US East → New Jersey / New York
- US West → Las Vegas
- Asia → Las Vegas
- South America → Miami

The trap is tutorial age. Most of the Anycast walkthroughs floating around were written in 2019 or earlier, when BuyVM ran three locations, and they'll tell you to buy Las Vegas, New York and Luxembourg and get on with it. Follow one of those and you end up in the Stallion panel trying to assign an IP for a network that has no Miami endpoint, with the assignment step documented as requiring instances in every location. The fix is boring: count the locations in the store before you order anything, and buy one slice in each.

👉 [Start with one KVM slice per location](https://my.frantech.ca/aff.php?aff=7343)

One more scope note: the current wiki and panel guide describe the KVM flow only. OpenVZ appeared in the original 2014 announcement with a separate `ha0` interface, and that path isn't documented for self-service today. If you're on an old OpenVZ plan, ask support before planning around it.

## Setup walkthrough: four steps in Stallion

Everything happens in the Stallion control panel, which Frantech wrote in-house rather than licensing SolusVM or Virtualizor.

1. On any one of your VPS, open the **Networking** tab, click the gear next to the main IP, and choose **Assign Anycast IP Address**. You'll be offered up to five; take one.
2. On **every** applicable VM, go to Networking, switch that Anycast IP to **on**, and hit **Save Changes**.
3. Inside each VM, bind the regular IP to `eth0` and the Anycast IP to `eth0:0`, filling in **only Address and Netmask**.
4. Restart networking or reboot the VM.

A working `/etc/network/interfaces` looks like this (`eth0:anycast` is just a friendlier name for `eth0:0`):


auto eth0
iface eth0 inet static
    address   209.141.56.135
    netmask   255.255.255.0
    gateway   209.141.56.1

auto eth0:anycast
iface eth0:anycast inet static
    address   198.251.86.22
    netmask   255.255.255.0


The two rules people get wrong:

**No default gateway on the Anycast address.** Anycast routing makes outbound paths unpredictable, so there's no guarantee return traffic comes back to the location it left. A gateway on that interface either does nothing or breaks things. Leave the field out.

**The Anycast IP is never handed out by DHCP.** IPs marked as anycast or failover must be configured by hand inside the OS. If you're used to BuyVM's DDoS-protected IPs appearing automatically over DHCP, this is the opposite behaviour, and no amount of rebooting will populate the address for you.

## Things the documentation buries

The panel has more than the four setup steps suggest, and a few limits only appear in the wiki:

- **Five Anycast IPs per account**, self-service. More requires a ticket. One is enough for almost everyone.
- **DDoS firewall rules take up to 5 minutes to apply.** Don't assume a rule failed because nothing changed in thirty seconds.
- **DDoS protection is requested, not automatic.** The Anycast page says to contact support; the panel also exposes the toggle. BuyVM's own pages quote more than one figure for DDoS add-ons across product lines, so confirm the $5.00/month per Anycast IP when you open the ticket.
- **Backups start at $0.50/mo** on the 512MB and 1GB slices and run at 10% of the plan price above that. Nightly at midnight GMT-7, restores from the Backups & Snapshots tab. Off-site copies in Dallas are described as "soon" on the wiki, so don't count them as live.
- **Five free snapshots** per instance, which is the cheap way to survive a bad network config change.
- **BGP sessions are free but gated**: you need a ticket to get your ASN approved, and the wiki section is still marked work in progress.
- **The API is basic**: start, stop, reboot, a few other calls. Anything resembling full automation isn't there.
- **Block storage slabs run $1.25/month per 256GB** and can be moved between services in the same facility without a reboot, which is handy if one node in your Anycast set needs to hold more content.

👉 [See what a KVM slice includes before you buy four](https://my.frantech.ca/aff.php?aff=7343)

## Who shouldn't buy this

If your visitors are all in one country, Anycast does nothing for you. Routing is the entire product: with a single audience region, traffic has one place to go and a plain VPS performs identically. Buy one small slice and stop reading.

The same applies if you run a single site on a single origin with no plan to replicate content. Anycast routes packets to the nearest server; it doesn't sync your files, your database or your TLS certificates. Four slices means four copies of everything to keep in step, and that operational work is the real cost, well past the $96/year in VPS bills.

Skip it too if you wanted a managed setup or expected OpenVZ. Frantech's slices are unmanaged, and the modern docs are KVM-only.

The one case where the extra $5.00/month is easy to justify: you're buying Anycast because you expect attacks. Routing and scrubbing are separate line items, and the scrubber is the paid one.

## Final decision rules

- **One region, one audience** → one slice, no Anycast. The 512MB annual slice is the cheapest entry point.
- **Multi-region serving** → smallest slice in each of the four locations, one Anycast IP, $0 extra for routing.
- **Multi-region plus uptime requirements** → add a second instance in each region with IP failover, so the Anycast IP survives maintenance.
- **Under attack or expecting to be** → add the $5.00/month per IP DDoS protection and file the request early; firewall changes and provisioning both take time.

Before checkout, verify three things: which locations currently have stock, the price the store actually charges versus the slice page, and whether the DDoS add-on is ordered by ticket or from the panel. Those three answers change the total more than any plan choice does.

👉 [Compare BuyVM plans and start your Anycast build](https://my.frantech.ca/aff.php?aff=7343)
