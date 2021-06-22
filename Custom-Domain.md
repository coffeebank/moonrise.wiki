> Questions:
> **How do I set a custom domain?**

<br>

GitHub Pages and Moonrise make using your own domain fast and easy.

<br>

## 1. Get a Domain

A domain name is usually not free, but they are very cheap (some less than $1 USD/month).

Here are some recommended registrars:
- [Google Domains](https://domains.google.com)
- [Namecheap](https://namecheap.com)
- [Porkbun](https://porkbun.com)

***DO NOT** use GoDaddy. [They](https://stonedigital.com.au/blog/4-reasons-why-you-should-avoid-godaddy/) [are](https://www.reddit.com/r/webhosting/comments/lovo9v/is_godaddy_still_bad/) [expensive](https://www.hasoptimization.com/2019/01/godaddy-possibly-the-worst-web-hosting-company-available/) [and](https://downdetector.com/status/go-daddy/) [bad](https://onlinemediamasters.com/slow-wordpress-hosting-godaddy/). You will regret it.*

Do not go for "free domains" like `.tk`. They often come with bad terms, such as being able to take down your site anytime, force you to pay big $$$$$ to keep using it after a year, or inject ads into your site.

<br>



## 2. Setting up GitHub

Next, you need to direct GitHub Pages (which is hosting Moonrise) to point to the custom domain name you own.

[Follow this guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) to make sure your DNS settings and GitHub repo settings are set up properly.

To make things easier, here's a video:

> [Tutorial How to Setup Custom Domain on GitHub Pages (Andy)](https://youtu.be/cnA4w1zw8B0?t=40)

<br>

## 3. Setting up Moonrise

In Moonrise's `_config.yml` file, these are the first 5 lines:

```
# Set this website's info
# Change "coffeebank" to your GitHub username
# Change "moonrise" to your repository name
url: "https://coffeebank.github.io"
baseurl: "/moonrise"
```

The way this code works is that there is a domain (url) setting, and a folderpath (baseurl) setting, for if you want to host Moonrise on a `https://domain.com/folderpath` formatted domain.

To host it on your own `domain.com` itself, change the settings to as follows:

```
url: "https://yourcustomdomain.com"
baseurl: ""
```

**Make sure that the "url" field does NOT have a / at the end.**

Replace `yourcustomdomain` with your custom domain.