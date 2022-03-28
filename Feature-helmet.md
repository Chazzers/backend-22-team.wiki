# Research for feature helmet

[Why do you need Helmet in NodeJs? - Siddharth Udeniya](https://dev.to/sid__/why-do-you-need-helmet-in-nodejs-h1b) - also the comment by Joe Honton

In this article a lot of the headers are explained. But the comment by Joe Honton states that only the 4 standard headers can be useful for every project and the other http headers should only be used explicitly when you need them.

The 4 standard headers are: 

1. `Content-Security-Policy`
2. `Referrer-Policy`
3. `Strict-Transport-Security` is not actually necessary as its better to firewall a port and serve with a safe tls.
4. `Expect-CT` is deprecated

So the headers i will use for this project are the first two headers: `Content-Security-Policy` and `Referrer-Policy`. You can implement these headers through the following lines of code:

```javascript
app.use(helmet.contentSecurityPolicy())
app.use(helmet.referrerPolicy())
```

## The 'Content-Security-Policy' header

This header is used for migitating xss attacks. These are attacks in which malicious code is injected into a website.

## The 'Referrer-Policy' header

This header can be used for protecting requests sent by a user to a website where third party scripts are loaded in the website. It's possible for third party scripts to also receive headers with sometimes private information. With this header you can prevent the third party scripts to receive requests these scripts are not supposed to. While this project does not use third party scripts, we will still use this extra header.