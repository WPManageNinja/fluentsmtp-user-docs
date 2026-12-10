# Connect Cloudflare With FluentSMTP

In FluentSMTP, you can integrate **Cloudflare** to improve email deliverability and authenticity. Cloudflare connects through its own **Email Sending API**, making it a fast and reliable mailer option for WordPress.

This article will guide you through integrating Cloudflare into WordPress using the FluentSMTP plugin to send emails via SMTP.

## Prerequisites

- FluentSMTP installed and activated ([installation guide](/install-and-activate-fluentsmtp))
- An active Cloudflare account with a sending domain added and **Email Sending** enabled for it (SPF, DKIM, and DMARC records published and verified)

## Configuring Cloudflare

First, go to **FluentSMTP** from **Settings** of **WordPress** **Dashboard** in the left sidebar. If you are already connected to any email service provider, click the **+ Add Connection** button on the **Settings** page first.

![Add Connection Button in FluentSMTP Settings](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/01-select-cloudflare-provider.webp)

This will take you to the **Add Connection** page, where you can select **Cloudflare** from the given **Connection Providers**.

![Cloudflare Selected in Connection Providers](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/select-cloudflare-2.webp)

After you choose the provider, it will take you to the **Add Connection** page where you will get all the options to connect your **Cloudflare**.

> [!Note]
> Additionally, if you want to change the connection provider, simply click the **change** button right next to the **Cloudflare** tab.

**Here, you need to provide –**

- **From Email**: The "From Email" should be on a domain that is verified for Email Sending in your Cloudflare account.

- **From Name**: From name can be anything you want. You can use a combination of your name and company name.

- **Force Sender Name**: Check the box to always use the "From Name" above for outgoing emails, regardless of what the sending code specifies.

- **API Token**: The API Token has to be obtained from **Cloudflare**. To learn how to get it, follow the next section below.

- **Cloudflare Account ID**: This also has to be obtained from **Cloudflare**, alongside your API Token.

Once you provide all the necessary information, click the **Save Connection Settings** button.
And, your **Cloudflare** will be connected with your **FluentSMTP** plugin.

![Cloudflare Add Connection Page](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/02-cloudflare-connection-form.webp)

### Get API Token from Cloudflare

First, log into your [Cloudflare Account API Tokens](https://dash.cloudflare.com/) page and click the **Create Token** button.

![Create Token Button on Cloudflare Account API Tokens Page](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/03-cloudflare-api-tokens.webp)

> [!Note]
> For a shortcut, click the **Create a Cloudflare API token** link in the **Get your API token** sidebar beside the FluentSMTP connection form. It opens Cloudflare's token form with the **Email Sending** edit permission already filled in, so you only need to pick your account, keep **Entire Account**, and create the token. If you enter your **Cloudflare Account ID** in the form first, the link goes straight to that account.

Now, give your token a **Token name**, set **Permission policies** to **Custom**, add a policy scoped to **Entire Account**, then search for **Email** and check both **Read** and **Edit** under **Email & Messaging → Email Sending**.

![Custom Permission Policy for Email Sending](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/04-cloudflare-token-permissions.webp)

Then, review your token on the **Review token** page, and click the **Create token** button.

![Review Token Page with Create Token Button](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/05-cloudflare-review-token.webp)

Here is your **Account ID** and **API Token**, copy both by clicking the **copy** icon next to each.

> [!Note]
> Make sure you copy the token and store it somewhere safe and accessible, as it is only displayed once. If you lose it, you'll need to generate a new one by repeating the previous steps.

![Token Created Successfully Dialog with Account ID and API Token](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/06-cloudflare-token-created.webp)

Then, go back to the desired **Add Connection** page under **Settings** from the **Fluent SMTP Navbar** and **paste** the **API Token** and **Cloudflare Account ID** you copied from **Cloudflare** into their respective boxes.

Once you input all the necessary information, finally, click the **Save Connection Settings** button.
And, your **Cloudflare Server** will be connected to your **FluentSMTP**.

> [!Note]
> The sender domain must be added to this Cloudflare account with Email Sending enabled, and its SPF, DKIM, and DMARC records published, before FluentSMTP can send through it.

![Cloudflare Connection Form with API Token and Account ID Pasted In](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/cloudflare-credential-added-7.webp)

## Details of Cloudflare API Settings

- **Store API Keys in DB**: By default, this is enabled and strongly recommended. This will keep the information in the Databases in Encrypted format.

- **Store API Keys in Config File**: This allows you to store the access keys in the following section inside the **wp-config.php file** by the following directives.

Simply **copy** the **following** **snippet** and **replace** the **stars** **with** the **corresponding** **credential**. Then simply **paste** **it to the wp-config.php file** of your **WordPress** **installation**

```
define( 'FLUENTMAIL_CLOUDFLARE_API_KEY', '********************' );
define( 'FLUENTMAIL_CLOUDFLARE_ACCOUNT_ID', '********************' );
```

![Store in wp-config.php Tab with API Key and Account ID Snippet](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/cloudflare-api-settings-8.webp)

## Configured Cloudflare

Here, you can see that your **Cloudflare** is connected and listed under **Active Email Connections**, ready to send emails from your WordPress site. Click the **three-dot (...)** button next to the **Cloudflare** connection to **Set as Default**, **Set as Fallback**, **View** the connection details, or **Delete** the connection.

![Cloudflare Connection Options Menu in Active Email Connections](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/07-configured-cloudflare.webp)

> To learn the details about **General Settings**, read this [Documentation](/fluentsmtp-settings).
Additionally, it is recommended to send a test email to check whether the configuration is successful or not, to learn how to send a test email in detail, read this [Documentation](/introduction-to-fluentsmtp-dashboard).

![Send Test Email](/images/delivery-connections/connect-cloudflare-with-fluentsmtp/send-test-email-10.webp)

That's all about Configuring FluentSMTP with **Cloudflare** to send emails from the WordPress website.
