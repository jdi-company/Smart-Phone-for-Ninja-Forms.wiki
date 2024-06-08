Keywords: IP Lookup doesn't work; console returns error: "Limit Exceed"; IP Lookup doesn't change country; How to setup IP Lookup;

## Intro
Smart Phone for Ninja Forms has an option to automatically set the user's country based on their IP address.<br>
We use **ipinfo.io** to get users IP address and country as it provides **50,000 requests per month** which is more than enough for small and medium businesses. If you exceed this limit, you can choose any plan on ipinfo.io and put their API key in the field settings.

## Find the IP Lookup option
To find the option:
1. Open your **Ninja Form**;

<img width="300" alt="image" src="https://github.com/JDI-company/Smart-Phone-for-Ninja-Forms/assets/64497493/71e58e28-4b4b-4051-a9c3-328ca88defe2">

2. Click on the **Smart Phone field**;
3. Open field settings;
4. Extend **Restrictions** settings;

<img width="300" alt="image" src="https://github.com/JDI-company/Smart-Phone-for-Ninja-Forms/assets/64497493/203b468b-77ad-4ad5-984d-41abfd38dad0">

5. At the top of the extended settings you can find two options: **ALLOW IP LOOKUP**, **IP LOOKUP API KEY**;

**NOTICE:** To find "IP LOOKUP API KEY" you should enable "ALLOW IP LOOKUP".

<img width="300" alt="image" src="https://github.com/JDI-company/Smart-Phone-for-Ninja-Forms/assets/64497493/785f6c9f-a66f-4949-9619-04baa9137c95">

## Find API Key

1. Open [ipinfo.io](https://ipinfo.io);
2. Sign up with a method you prefer (by google, github or manually);
3. At the left sidebar click on the "Token";

It's a page where you can find your unique "**Token**".<br>
To copy this token you can click on "**Copy to Clipboard**" and paste token in the settings field.

<img width="300" alt="image" src="https://github.com/JDI-company/Smart-Phone-for-Ninja-Forms/assets/64497493/f8a8f064-9e63-4472-90a9-5efcf49c2fcb">


### IMPORTANT: Restrict domain access to the token
You can use this feature to only allow requests made from certain domain names. Requests not originating from these domain names will be blocked. Note that any subdomain in the whitelisted domain will also be able to make requests.

We **INSIST ON USING THIS RESTRICTION** because we use **JavaScript** to make requests to **ipinfo.io**, so token **CAN GET EVERYONE**

1. At the left sidebar click on the "**Token**";
2. Scroll down to the "**Token Security**";
3. Write your domain to the "**Whitelist Referring Domains**" list;
4. Click "**Save**";

<img width="300" alt="image" src="https://github.com/JDI-company/Smart-Phone-for-Ninja-Forms/assets/64497493/f13dc1b3-c5df-433f-afc9-b9abc276c8ce">
