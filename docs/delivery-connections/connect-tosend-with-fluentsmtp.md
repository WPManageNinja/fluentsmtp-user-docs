# Connect toSend With FluentSMTP

**toSend** is an email sending API for WordPress sites, offering a 30-day free trial with 5,000 emails and no credit card required to get started. Connecting it to **FluentSMTP** lets your site route its emails through toSend instead of your host's default mail setup.

Learn how to connect **toSend** as an email sending provider by following the steps with the screenshots below –

## Prerequisites

- FluentSMTP installed and activated ([installation guide](/install-and-activate-fluentsmtp))
- An active toSend account with a verified sending domain

> [!Note]
> toSend was added as a FluentSMTP connection provider in v2.2.95, and since v2.5.0 it is FluentSMTP's recommended provider. Don't have a toSend account yet? [Start a free trial](https://tosend.com/?fluent-smtp=connect). It includes 30 days and 5,000 emails at no cost, with no credit card required. After that, it costs $5 a month per workspace with 12,500 emails included, and $0.40 per 1,000 emails beyond that.

## Configuring toSend

First, go to **FluentSMTP** from **Settings** of **WordPress Dashboard** in the left sidebar. If you are already connected to any email service provider, click the **+ Add Connection** button on the **Settings** page first.

![Add Connection Button in FluentSMTP Settings](/images/delivery-connections/connect-tosend-with-fluentsmtp/add-connection-1.webp)

This will take you to the **Add Connection** page, where you can click the **toSend** tile, marked **Recommended**, from the given **Connection Providers**. On a site with no connection yet, the setup wizard shows toSend in its own row at the top.

![Choose Connection Provider](/images/delivery-connections/connect-tosend-with-fluentsmtp/choose-connectrion-provider-2.webp)

After you choose the provider, it will take you to the **toSend API Settings** page where you will get all the options to connect your toSend account. The **Get your API key** sidebar beside the form walks through the same steps as below, and links to **Create a toSend account** if you don't have one yet.

> [!Note]
> If you want to change the connection provider, click the **Change** button right next to the toSend tab at the top of the page.

**Here, you need to provide –**

- **From Email:** The email address you want to send from. This must be on a domain verified in your toSend account.
- **From Name:** This can be anything you want, such as your name or company name.
- **Force From Email:** Checked by default and recommended. This always sends using the "From Email" above, regardless of what the sending code specifies.
- **Force Sender Name:** Check the box to always use the "From Name" above for outgoing emails, regardless of what the sending code specifies.
- **API Key:** The credential obtained from your toSend account, described in the next section.
- **Additional Sender Emails:** Optional — add more From addresses that route through this same toSend connection. Each one must also be on a domain verified in your toSend account.

![toSend Add Connection Form](/images/delivery-connections/connect-tosend-with-fluentsmtp/add-connection-3.webp)

## Get API Key from toSend

First, sign in to your [toSend dashboard](https://dash.tosend.com/) and open **Domains**. Add your sending domain if you haven't already, then publish the **DKIM** and **SPF** DNS records toSend shows for it at your DNS provider.

Once the records are in place, click the **Verify DNS Records** button. toSend also checks automatically every 10 minutes, so verification can complete even if you don't click it.

![DKIM and SPF DNS Records with Verify DNS Records Button on toSend](/images/delivery-connections/connect-tosend-with-fluentsmtp/domain-verification-4.webp)

Now, open **API Keys** from the left sidebar and click the **+ Create API Key** button.

![Create API Key Button on the toSend API Keys Page](/images/delivery-connections/connect-tosend-with-fluentsmtp/api-keys-5.webp)

Give the key a **Name**, optionally restrict it to one **Domain** (leave this blank to allow all your verified domains), then click the **Create** button.

> [!Note]
> Create a sending key for FluentSMTP, not an Admin key.

![Name and Create Button in the Create API Key Dialog](/images/delivery-connections/connect-tosend-with-fluentsmtp/create-api-key-6.webp)

Then, click the **copy** icon next to the key to copy it, and keep it safe for the next step, you won't be able to see it again. Click **Done** once you've copied it.

![API Key Created Dialog with Copy Icon](/images/delivery-connections/connect-tosend-with-fluentsmtp/copy-api-created-7.webp)

## Configured toSend

Once you paste the **API Key** into FluentSMTP, enter a **From Email** on your verified domain, and click the **Save Connection Settings** button, your toSend connection is ready to send emails.

![toSend Connection Form with API Key and Sender Details Saved](/images/delivery-connections/connect-tosend-with-fluentsmtp/enter-api-key-8.webp)

## Details of toSend API Settings

Under **Where should FluentSMTP keep it?**, choose one of the following:

- **In the database**: Selected by default and recommended. This keeps the API key in the database in encrypted format.
- **In wp-config.php**: This lets you store the API key in your site's **wp-config.php** file instead, using the following directive.

Copy the snippet below, replace the stars with your own API key, and paste it into the **wp-config.php** file of your WordPress installation.

```
define( 'FLUENTMAIL_TOSEND_API_KEY', '********************' );
```

![In wp-config.php Option with API Key Snippet](/images/delivery-connections/connect-tosend-with-fluentsmtp/store-configure-9.webp)

> [!Note]
> To learn the details about **General Settings**, read this [documentation](/fluentsmtp-settings). It's recommended to send a test email to confirm the configuration works — see the [dashboard overview](/introduction-to-fluentsmtp-dashboard) for how to do that.

That's all about connecting FluentSMTP with toSend to send emails from your WordPress website.
