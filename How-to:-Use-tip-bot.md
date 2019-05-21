# /r/MoneroTipsBot: An open-source, non-custodial, on-chain tipping service.

Brought to you by the /r/Monero community.

# Note: The bot is currently in Beta

That means all Monero is running on the testnet.

## Getting started

New to the tip bot? You've come to the right place! To get started, all you have to do is [message the bot](https://www.reddit.com/message/compose/?to=MoneroTipsBot&subject=My+info&message=Hit+%27send%27+and+the+bot+will+create+you+an+account!) for your public address, and you can send Monero and be off tipping!

*****

## How to use

*****

### Tipping

To tip somebody's post, reply directly to them with `/u/MoneroTipsBot <amount> tXMR`, and the bot will take care of the rest! For example, commenting `/u/MoneroTipsBot 0.25 tXMR. Thanks for the tutorial!!` will tip whoever you've just replied to 0.25 tXMR from your balance.

### Checking your balance

[(Click here!)](https://www.reddit.com/message/compose/?to=MoneroTipsBot&subject=My+info&message=Hit+%27send%27+and+the+bot+will+tell+you+your+balance+:\)).

To check your balance and public address, PM /u/MoneroTipsBot with the subject as 'My info' (message box can be anything). The bot will reply displaying your public address and total balance, including incoming transactions.

### Checking your public address

[(Click here!)](https://www.reddit.com/message/compose/?to=MoneroTipsBot&subject=My+info&message=Hit+%27send%27+and+the+bot+will+tell+you+your+public+address+:\)).

Same as checking the balance, PM /u/MoneroTipsBot with the subject 'My info' (message box can be anything), and the bot will reply and let you know!

### Withdrawing

[(Click here!)](https://www.reddit.com/message/compose/?to=MoneroTipsBot&subject=Withdraw+0+XMR&message=Replace+this+line+with+your+public+address!).

To withdraw any part of your balance, PM /u/MoneroTipsBot with the subject as `Withdraw <amount> XMR` and the message as just your address. For example, messaging /u/MoneroTipsBot `Withdraw 0.75 XMR` with the message content `44AFFq5kSiGBoZ4NMDwYtN18obc8AemS33DBLWs3H7otXft3XjrpDtQGv7SqSsaBYBb98uNbr2VBBEt7f2wfn3RVGQBEP3A` will withdraw 0.75 Monero to that address. Warning: withdrawals cannot be reversed once they are done!

### Donating to the CCS

The Community Crowdsource System is funded by generous community members in order to pay for development. If you would like to donate, please do so here:

**Donation:**

Amount of your balance | [100%](https://www.reddit.com/message/compose/?to=MoneroTipsBot&subject=Donate+100%+of+my+balance&message=Hit+%27send%27+to+donate+100%+of+your+balance+to+the+CCS.) | [75%](https://www.reddit.com/message/compose/?to=MoneroTipsBot&subject=Donate+75%+of+my+balance&message=Hit+%27send%27+to+donate+75%+of+your+balance+to+the+CCS.) | [50%](https://www.reddit.com/message/compose/?to=MoneroTipsBot&subject=Donate+50%+of+my+balance&message=Hit+%27send%27+to+donate+50%+of+your+balance+to+the+CCS.) | [25%](https://www.reddit.com/message/compose/?to=MoneroTipsBot&subject=Donate+25%+of+my+balance&message=Hit+%27send%27+to+donate+25%+of+your+balance+to+the+CCS.)
:--|:--|:--|:--|:--


[Donate custom amount of XMR](https://www.reddit.com/message/compose/?to=MoneroTipsBot&subject=Donate+0+XMR&message=Hit+%27send%27+to+donate+the+amount+of+Monero+in+the+subject+line+to+the+general+dev+fund+:\))

**Top Donators**

Username | Amount
:--|:--


### Extracting your private key

**Warning: If you share your private key with anyone, you may lose your funds.**

[(Click here!)](https://www.reddit.com/message/compose/?to=MoneroTipsBot&subject=My+private+info&message=I+understand+this+will+give+me+my+PRIVATE+key+that+can+be+used+to+access+my+funds.).

If you're sure you understand what your private key can do, and how to use it, PM /u/MoneroTipsBot with the subject `My private info`. The bot will reply displaying your public address, total balance, and your private key (mnemonic) which you can use to export funds/import into another wallet.

*****

## F.A.Q.

*****

### Is this real Monero!?!?!?

The bot will be using testnet Monero until version 14.1.0 comes out, because that's the version I need to make it go live with stability!

### Someone sent me a tip! How can I withdraw it for money?

This depends on few factors, such as what country you're from and how much you've received. For large amounts, you can use any [Exchange](https://www.getmonero.org/community/merchants) that supports Monero, or for smaller amounts, it may be easier to spend at [Merchants & Services](https://www.getmonero.org/community/merchants) that accept Monero instead.

### Why is all my Monero unconfirmed? I want to send more tips!

Monero works by sending your Monero to a destination, then all the return "change" back to yourself. This means if you only ever received Monero from 1 source, you can only make 1 transaction at a time. The easiest and quickest way to get around this is to tip yourself your entire balance, since the bot splices the change output.

### How much Monero is too much?

Do not store more Monero on the tipping service than you can afford to lose. While the private key is given to you and you can withdraw at any time, there is no guarantee the platform cannot be hacked or a Reddit admin won't listen in on the seed being sent. The tipping service is designed for lightweight ecosystem involvements, not for buying a house or a new car.

### Do you own a copy of my private key?

Yes!! So don't store too much. While it is stored encrypted on the service, until someone can figure out how I can circumvent this I'll have access to your keys and funds. So don't store more than you're willing to lose, and back up your private key in case the service ever goes down!

### Is it open source?

Absolutely! The code is free to learn from, copy or redistribute and is available on Github [here](https://github.com/dginovker/MoneroTipper).

### How can I verify transactions are occurring on-chain?

After a successful tip, you can take the tx key and input it to a Monero block explorer, such as [MoneroBlocks](https://moneroblocks.info/). Since Monero is private, the amount and addresses are hidden, but you can still verify the transaction took place, and verify further details by exporting your private key and looking it up in a local wallet.

*****

## Report a bug

If you found a bug, either message me [here](https://www.reddit.com/message/compose/?to=OsrsNeedsF2P&subject=/u/MoneroTipsBot%20bug%20report!&message=Please%20be%20as%20detailed%20as%20possible.%20What%20happened?%20What%20should%20have%20happened?%20Thank%20you!) or sent me an email at cryptonotev7@protonmail.com.

*****

## Terms of use

*****

By participating in the tipping service you agree to not use it for illegal activities, break sitewide rules, or to otherwise harm or harass other users. You are responsible for ensuring the safety of your funds. The service may always go down, so the user is expected to back up their private seed as soon as they start using it. There is no guarantee of reimbursement in the event of loss of funds, either through you forgetting your password or through someone breaking into the server. The source code is published on Github [here](https://github.com/dginovker/MoneroTipper), so if you spot a potential security flaw please let me know ASAP either through a Reddit PM to /u/OsrsNeedsF2P, or an email to cryptonotev7@protonmail.com.