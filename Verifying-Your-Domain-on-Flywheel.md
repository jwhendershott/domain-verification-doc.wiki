# Verifying Your Domain on Flywheel

## Verify Your Domain on Flywheel Manually

Verifying your domain on Flywheel’s servers confirms ownership and prevents unauthorized use of your domain. Domain verification is required whenever a new domain is added to your Flywheel Dashboard.

> 📝 **Note:** Even if your domain was previously pointed to Flywheel on another site, the existing verification TXT record must be updated. If no TXT record is present, you'll need to create a new one.

---

## Table of Contents

- [The Basics](#the-basics)
- [Viewing Your TXT Record](#viewing-your-txt-record)
- [Updating Your TXT Record](#updating-your-txt-record)
- [Verifying Connection](#verifying-connection)
- [Need Help?](#need-help)

---

## The Basics

If your DNS is pointed to Flywheel, sufficient time has passed for propagation, and the DNS status in your Flywheel Dashboard still shows as **Not Connected**, it’s likely that the required TXT record to verify ownership is missing.

---

## Viewing Your TXT Record

1. In your Flywheel Dashboard, go to the site’s **Overview** tab.
2. In the **Domains** card, hover over the three-dot icon and click **Update DNS** to view the required DNS records.

![Demo GIF](https://raw.githubusercontent.com/jwhendershott/domain-verificaiton-doc/blob/main/assets/0519.gif)

![0519](https://github.com/user-attachments/assets/9443fa63-51d2-46ad-9e49-2b365f1a09e3)

> 📝 **Note:** If you're prompted to log in to your DNS provider, click **I’LL UPDATE MY DNS MANUALLY**. This won’t make any changes but will allow you to view the DNS records needed to point your domain.

---

## Updating Your TXT Record

1. In a separate browser tab, log in to your domain registrar’s admin panel and navigate to your DNS settings.

> ⚠️ **Warning:** The registrar listed in the **Domains** card under the **Overview** tab may not be accurate. Flywheel provides its best guess based on available data, but it may not reflect where your domain is actually managed.

2. Create a new DNS record if one doesn’t already exist.  
   If a `domain-verification` TXT record is already present, simply update it with the new value.

### TXT Record Format

| **Type/Record** | **Host/Label**          | **Value**                                      |
|------------------|--------------------------|------------------------------------------------|
| TXT              | `domain-verification`    | Paste the provided TXT value from Flywheel.    |

If this is your first time working with DNS records, some of the terminology may be unfamiliar. If you get stuck, refer to our [Glossary of DNS Terms](https://getflywheel.com/wordpress-support/glossary-of-dns-terms/) for helpful definitions.

---

## Registrar-Specific Instructions

While this is a general guide to updating TXT records, we also provide registrar-specific instructions:

- [Glossary of DNS Terms](https://getflywheel.com/wordpress-support/glossary-of-dns-terms/)
- [Set Up My DNS](https://getflywheel.com/wordpress-support/how-do-i-set-up-my-dns/)
- [GoDaddy](https://getflywheel.com/wordpress-support/pointing-domains-flywheel-godaddy/#txt)
- [Cloudflare](https://getflywheel.com/wordpress-support/how-do-i-set-up-cloudflare-on-flywheel/)
- [Hover](https://getflywheel.com/wordpress-support/pointing-domains-flywheel-hover/#txt)
- [Namecheap](https://getflywheel.com/wordpress-support/pointing-domains-flywheel-namecheap/#txt)
- [Bluehost](https://getflywheel.com/wordpress-support/pointing-domains-flywheel-bluehost/#txt)
- [Google Domains](https://getflywheel.com/wordpress-support/pointing-domains-to-flywheel-from-google-domains/#txt)
- [eNom](https://getflywheel.com/wordpress-support/pointing-domains-to-flywheel-enom/#txt)
- [Network Solutions](https://getflywheel.com/wordpress-support/pointing-domains-to-flywheel-from-network-solutions/#txt)
- [Squarespace](https://getflywheel.com/wordpress-support/how-to-point-your-domain-to-flywheel-from-squarespace/#txt)
- [Wix](https://getflywheel.com/wordpress-support/how-to-point-your-domain-to-flywheel-from-wix/#txt)

---

## Verifying Connection

Once your TXT record has been added or updated and the change has propagated, the **DNS status** in your **Domains** card should update to **Connected**, and your site should begin loading at your domain.

![dashboard](https://github.com/user-attachments/assets/38cea527-8455-485c-a45d-a41863aef6b4)

---

## Need Help?

If you have questions or need assistance, our [Happiness Engineers are here to help](http://app.getflywheel.com/help)!
