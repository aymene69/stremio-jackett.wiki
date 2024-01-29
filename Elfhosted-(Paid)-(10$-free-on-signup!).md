This guide illustrates how to use [ElfHosted](https://elfhosted.com) to run the addon solution for $US4.50/month (*2 months free*)

<details>
<summary>FAQ</summary>

### What is ElfHosted?

ElfHosted is a [geeky, open-source](https://elfhosted.com/open/) subscription-based hosting platform (*There's a more complete, polished, and always-up-to-date guide available at [here](https://elfhosted.com//guides/media/stream-from-real-debrid-with-stremio-jackett/)*)

### Why pay to host an open-source product I can host myself?

ElfHosted is built on Kubernetes, **by** [geeks](https://geek-cookbook.funkypenguin.co.nz), **for** geeks who want love to plug things together and watch them run, but don't necessarily want to hassle of maintenance, availability, security, and upgrades.

### What do I get?

You get your selected apps behind SSO, health checks, a file browser, and an instance of [Kubernetes Dashboard](https://elfhosted.com/app/kubernetes-dashboard/) to peek behind the scenes!

### What will it cost?

ElfHosted works on daily subscription model - [Jackett](https://elfhosted.com/app/jackett/) and [Stremio-Jackett](https://elfhosted.com/app/stremio-jackett/), combined, will cost $US0.15/day, or ~$US4.50/month. Users get $10 free credit on signup, which is enough to run the solution 2 months without

### Can I connect Stremio-Jackett to my own Jackett instance?

No, the two apps are tightly integrated with the rest of the ElfHosted platform (*like Flaresolverr*)
</details>

## Requirements

* [x] Real-Debrid / AllDebrid account (*other providers planned*)
* [x] An [ElfHosted account](https://store.elfhosted.com/my-account) (*you get $10 free credit*)

And from the [ElfHosted store](https://store.elfhosted.com):

* [x] [Jackett](https://store.elfhosted.com/product/jackett/)
* [x] [Stremio-jacket](https://store.elfhosted.com/product/stremio-jackett/)
* [ ] [Flaresolverr](https://store.elfhosted.com/product/flaresolverr/) (optional)

Add the apps above to your cart, or subscribe to a [convenient bundle]((https://store.elfhosted.com/product/stremio-jackett-bundle))

## How to set it up

### App dashboard

Log into your ElfHosted dashboard, at `https://<your username>.elfhosted.com`. You'll have dashboard links to Jackett and Stremio-Jackett

### Setup Jackett

Navigate to **Jackett** from your ElfHosted dashboard, add your preferred chosen indexers, and note your Jackett API key

(*Tip: every indexer you add slows down your query responses, so prefer to add **small** amounts of **high-quality** indexers*)

If you're using Flaresolverr, configure it in Jackett simply as `http://flaresolverr:8191`. When you apply the Flaresolver setting, Jackett will restart and 502 briefly. Wait a minute and retry :)

### Setup Stremio-Jackett

Navigate to **Stremio Jackett** from your ElfHosted dashboard, pick your debrid provider, and enter your provider API key, as well as your Jackett API key:

![](https://elfhosted.com/images/stremio-jackett-setup-1.png)

(It's not necessary to enter a Jackett URL, this is pre-configured for you)

### Install the Addon!

Click "**Install**" to allow your OS to open the link in Stremio, or right-click the **Install** button, and copy the long `stremio://` URL, and paste it into your Stremio search bar.

![](https://elfhosted.com/images/stremio-jackett-install-addon.png)

## What to expect

When you search in stremio, Stremio-Jackett will get to work - because the results are not cached, it may take 10-20s before they're presented in Stremio, but a successful search will look like this:

![](https://elfhosted.com/images/stremio-jacket-example-search.png)

### Why is searching so slow?

It depends wildly on your indexers. If you've added 20 indexers, Jacket will have to query **each** of them before presenting a result back to Stremio-Jackett. This may take longer than Stremio's addon timeout period, and so you may see no results.

Further, if you're using indexers which require Flaresolverr, then this solving process will also add further delay.

For optimal results, limit Jackett to as few, high-quality indexers as possible, ideally without Flaresolverr.

You can check the the logs of all the pods involved by using your [Kubernetes Dashboard](https://elfhosted.com/app/kubernetes-dashboard/)

## How do I get help?

1. For stremio-jackett support, get in touch [Discord](https://discord.gg/7yZ5PzaPYb), and file issues in the [GitHub repo](https://github.com/aymene69/stremio-jackett/)
2. For specific support re your ElfHosted configuration / account, see the [ElfHosted support options](https://elfhosted.com/get-help/)