# Info
Below are a few things Simplebot does and does not do to improve security
* SimpleBot requires a "trade" only key to operate 
  * no fund transfer can be performed, simply trading
  * [coinbase documentation](https://docs.pro.coinbase.com/#api-key-permissions)
* your copy of SimpleBot is keyed to you with fragments of your key / secret, so 
  * only you will be able to launch and run the program
  * the author of SimpleBot will never see your full key (nor ever ask for it)
* **only** makes calls to the coinbase pro endpoints listed at in their [api document](https://docs.pro.coinbase.com/#api)
* no account based endpoints are ever called, since SimpleBot keeps an offline ledger of funds, inventory, holds. For reference these are the account endpoints [api document](https://docs.pro.coinbase.com/#list-accounts)

# Extra Steps
For those extra paranoid the recommendations is to use a VM or hosted server. Additionally a _whitelist_ can be used to prevent all web requests other than to the these addresses.

For windows, this link talks about the process of whitelisting, [link](https://superuser.com/questions/988547/allow-only-white-listed-sites-on-windows-10)

Don't just take my word for it though, feel free to launch up your favorite network sniffing software ([wireshark](https://www.wireshark.org/) will work) and verify the above, spoiler, you won't find any foul play :)
