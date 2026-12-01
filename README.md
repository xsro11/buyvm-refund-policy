# BuyVM refund policy: the 3-day window, the payment methods it skips, and what happens to your money after it closes

BuyVM refunds credit card and PayPal payments within **3 days of the first order payment**, and the request has to go through a billing ticket. Crypto payments made through CoinPayments and Alipay payments are not refundable at all. The terms say it plainly in section 5,2,1: "Credit Card transactions are eligible for refund within 3 days of the initial order payment. A ticket must be submitted to the Billing Department to request a refund." PayPal is held to the same 3-day limit in every 2026 check of the policy I could find, including one dated 5 November 2026.

The policy text is four lines long. What decides whether you actually see the money again is the clock around it, the signup rules that can void your eligibility before you ever reach day three, and what BuyVM does with the balance when the window closes. All three are below, along with current slice pricing and a 72-hour test plan you can run inside the window.

> **Buying for the first time?** The 1 GB SLICE 1024 is the plan most people land on, listed at $3.50/mo on the plan page and $5.00/mo in the order store when both were checked on 21 October 2026. Pay by card or PayPal if you want the option to pull out inside 3 days.
> 👉 [Check the SLICE 1024 1 GB slice at $3.50/mo](https://my.frantech.ca/aff.php?aff=7343)

## Refund rules by payment method

| Payment method | Refundable | Window | Where the money goes |
| --- | --- | --- | --- |
| Credit card | Yes | 3 days from the first order payment | Back to the card, after a billing ticket is approved |
| PayPal | Yes | 3 days from the first order payment | Back to PayPal |
| Crypto via CoinPayments | No | None | Nowhere. Treat the spend as committed |
| Alipay | No | None | Nowhere |
| Account credit (Add Funds) | No | None | Stays as credit; cannot be withdrawn or transferred |

Two details in that table are easy to skim past. The window is tied to the **first order payment**, not to each renewal, so it is a one-shot option on a new account rather than something you can reuse every month. And the refund is not automatic on cancellation. Cancelling a service and requesting a refund are two separate actions, and only the ticket triggers the second one.

Requests go to the billing department through the client portal at my.frantech.ca; billing@frantech.ca is the published billing address for pre-sales and billing questions. Keep the whole exchange in one ticket thread. Billing is staffed 7:00–16:00 GMT-7 Monday to Friday, with Saturday hours of 8:00–12:00 and closures on Sundays and US market holidays, which matters more than it sounds when your clock is running.

## The refund clause that has nothing to do with you asking

Section 1,3 covers the opposite situation. If Frantech cancels your service "in its entirety without cause", you get a pro-rata refund of the amount corresponding to the unused portion of your service. That is compensation for a termination you did not request, and it exists alongside the 3-day customer-requested refund rather than replacing it.

The same section states that after cancellation or suspension your right to use the service stops immediately and you may not have access to stored data. A separate clause, 6,1,2, sends the value difference from a downgrade to account credit for the remainder of the billing cycle. Neither of these is a refund path you can trigger by choice.

## What a slice costs right now, and why there are two prices

BuyVM's plan page and its order store did not agree when both were checked on 21 October 2026. The plan page prices are below; the store numbers are in the note underneath.

| Plan | Config | Plan-page price | Billing | Order |
| --- | --- | --- | --- | --- |
| SLICE 512 | 512 MB RAM, 10 GB SSD, 1 vCPU (~15% of a physical core) | $24.00/yr | Annual | [Order SLICE 512](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 1024 | 1 GB RAM, 20 GB SSD, 1 vCPU (~25% of a core) | $3.50/mo | Monthly | [Order SLICE 1024](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 2048 | 2 GB RAM, 40 GB SSD, 1 vCPU (~50% of a core) | $7.00/mo | Monthly | [Order SLICE 2048](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 4096 | 4 GB RAM, dedicated core | $15.00/mo | Monthly | [Order SLICE 4096](https://my.frantech.ca/aff.php?aff=7343) |

**Store prices, Las Vegas, monthly only (checked 21 October 2026):** 512 MB at $3.00/mo, 1 GB at $5.00/mo, 2 GB at $10.00/mo. The 1 GB slice is $5.00/mo in the store against $3.50/mo on the plan page. Whether tax is included, and which of the two lists applies at checkout, was not stated on either page. Confirm the number on the payment step before you pay, because the refund you can request is calculated from what you were actually charged.

Billing is prorated to the first of the month. An order placed after the 20th is charged the remainder of the current month plus the following month, so a late-month signup can put more money on the table than the headline price suggests. There is no intro discount and no separate renewal price, so the price you see is the price that renews.

Add-ons sit outside the slice price and are worth knowing before you budget: a DDoS-protected IP is **$3.00/mo per IP** and is not bundled, Block Storage Slabs run $1.25/mo per 256 GB up to 10 TB, and automatic backups cost 10% of the base price of the instance, or $0.50/mo on the 512 MB and 1 GB slices, with nightly runs and 7-day retention. Every location includes 5 free snapshots per service.

👉 [See the current slice lineup and pricing](https://my.frantech.ca/aff.php?aff=7343)

## After day three, the money turns into credit

Past the window, cancelling a service before its due date deposits the unused part of the billing cycle into your account balance. Three properties of that balance decide how useful it is to you:

- **It does not expire** (section 4,2,1).
- **It cannot be withdrawn.** "Account credit may not be withdrawn or 'cashed out' in the form of a refund or other payment" (4,2,4).
- **It cannot be transferred.** "Account credit is non transferrable. No exceptions" (4,2,5).

So a $60 prepay on a slice you abandon in week two becomes $60 of credit that only works at BuyVM. You can top that balance up yourself through Add Funds in the client portal, which generates an invoice between $15.00 and $300.00 and deposits it automatically once paid (4,2,3), but you cannot convert it back to cash.

Cancellation itself runs on a schedule. Immediate-type cancellations are processed automatically at **1:00 AM GMT-7 the next morning**, not the moment you click. Once a cancellation executes, the data and backups are destroyed, the IP is reclaimed, and the process is irreversible. Backups are your responsibility, and BuyVM's own backup add-on is the only copy most customers have. A ticket filed late on day three can therefore land after the window, which is the single most common way people lose the option without ever being refused.

## Don't use a chargeback instead of the refund ticket

Section 5,5,1 is short and unpleasant. A chargeback or payment dispute results in immediate suspension of **all services on the account** until the dispute is removed, and the account is barred from placing further orders. The billing department can then terminate every service on the account without compensation.

That is a worse outcome than a refused refund. You lose the server, the credit, and the ability to buy anything else on that account, and you lose it on the same day you file. If the 3 days have passed and you are unhappy, the cancellation-plus-credit route at least leaves you something to spend.

## Who never gets to use the 3 days

Registration rules at BuyVM are strict, and they sit upstream of the refund policy. You must give a real first name, surname and residential address. P.O. boxes and mail-forwarding addresses are refused. Registration and ordering must come from your own residential ISP connection, which rules out VPNs, proxies, Tor and datacenter IPs. Account details have to match the payment method, and one person may not hold multiple personal accounts (3,2,1). Changes to account details require a ticket to billing (3,1,6).

Break those rules and section 2,1 applies: violations of the Acceptable Usage Policy can lead to immediate suspension or termination "without compensation". The wiki FAQ lists the specific triggers it acts on, including a blatantly false or incomplete name or address, signups from a VPN or proxy, paying with a PayPal account or card that is not in your name, multiple or shared accounts, and a PayPal email that does not match the Frantech account email. Accounts removed for those reasons are refunded and deleted, which is a removal rather than a refund you requested.

If you cannot or will not hand over a real identity tied to a residential address, the refund window is not your problem. The signup is. Tor and I2P relay, exit and bridge nodes are explicitly allowed, so the KYC requirement is about identity, not about what you run.

## How 3 days compares with the rest of the budget market

Third-party roundups of budget VPS providers put the common money-back window at 7, 14 or 30 days. BuyVM's 3 days is the short end of that range, and the practical consequence is that BuyVM has no trial period in any meaningful sense. The 3 days is the trial. If your workflow is "buy, install, see how it behaves under real load, then decide", you are compressing that entire evaluation into 72 hours, minus however long provisioning takes. Setup during business hours typically runs 1 to 3 hours, and new accounts can take up to 24 hours because of fraud checks, so assume you lose part of day one.

## A 72-hour test plan that fits inside the window

Run these in order and you will know by hour 60 whether to keep the slice.

1. **Open the port 25 ticket immediately.** Outbound traffic on ports 25, 465, 587 and 2525 is dropped by default at the network edge. Unblocking is available on request through a Billing or Sales ticket. Established accounts report approvals in minutes; brand-new accounts with no payment history have been refused. If mail is the reason you bought the slice, test it on day one, not day three.
2. **Benchmark against your actual workload.** A 512 MB slice carries roughly 15% of a physical core, the 1 GB about 25%, the 2 GB about 50%, and only the 4 GB gets a dedicated core. The wiki also warns that 512 MB instances tend to show poor network performance because of strict default buffer sizes.
3. **Test disk I/O.** KVM slices are provisioned with IDE-based disks by default for Windows compatibility, so run your own fio or dd test rather than assuming NVMe behaviour.
4. **Check the region you picked.** Luxembourg has documented peak-time bandwidth contention; US locations have stayed cleaner in third-party reports.
5. **Decide on backups before you cancel anything.** If you keep the slice, the backup add-on is $0.50/mo on the small plans. If you leave, nothing is retained.
6. **File the refund ticket early in the window, not on day three.** Billing hours are 7:00–16:00 GMT-7 on weekdays, and cancellations process at 1:00 AM GMT-7 the following morning.

👉 [Start a SLICE 1024 at $3.50/mo and test it inside the window](https://my.frantech.ca/aff.php?aff=7343)

## Suspension is not a refund, and the invoice clock is short

Invoices for recurring services are issued 10 days before the due date, and annual services 15 days before. Unpaid services are suspended 4 days past due and terminated 6 days past due. A suspension takes the service offline and withholds data access until the problem is resolved (6,4,1); it does not produce a refund, and the 3-day window has nothing to do with it.

Uptime is advertised at 99.9% with no formal SLA credit framework, and one third-party tracker records 99.98% measured. Support is ticket and email only, with no live chat and no phone. Recent community threads from late 2025 into 2026 document multi-hour outages and ticket replies that took over 24 hours on server-unreachable cases, while long-tenured customers report years of stability. Neither changes the refund terms; both should shape how much of your project you put on a single slice.

## The rule for your situation

- **Want a cheap, unmetered 1 Gbps box for a mail relay, Tor node, IRC bouncer or dev environment, and can verify your identity:** SLICE 1024 at $3.50/mo on the plan page. Pay by card or PayPal so the 3-day option exists.
- **Need storage more than compute:** a 512 MB slice plus Block Storage Slabs at $1.25 per 256 GB.
- **Need a real trial period before committing:** BuyVM is the wrong provider. Three days, part of which goes to provisioning and fraud review, is not a trial.
- **Cannot supply a real name, residential address and residential IP:** you will not reach the refund stage, so don't pay in crypto expecting an exit.
- **Planning to dispute the charge if you are unhappy:** cancel and take the credit instead. A chargeback freezes the whole account and can end it without compensation.

Two things to settle before you pay. First, read the amount on the checkout page rather than the plan page, since the two price lists still disagree and the refund is based on what you were charged. Second, decide now whether you are a card/PayPal customer who keeps the 3-day exit, or a crypto customer who does not have one.

👉 [Open a BuyVM slice and keep the 3-day card or PayPal refund option](https://my.frantech.ca/aff.php?aff=7343)
