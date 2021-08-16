Cross-site Request Forgery (CSRF) vulnerabilities can be used to trick a user’s browser into performing an unwanted action on your site.

Any function that your users can perform deliberately is something they can be tricked into performing inadvertently using CSRF. As we all know, in the most malign cases, CSRF attacks can spread themselves as a worm. (A worm is a malicious program that replicates itself in order to spread to other systems. Worms can take the form of executable programs that a user is tricked into downloading and executing. Worms like SAMY make use of cross-site scripting to spread via JavaScript.) 

<b>RISKS:</b>
| <b>Prevalence </b>  | <b>Exploitability </b> | <b>Exploitability </b> |
| ------------------- | ---------------------- | ---------------------- |
|        Common       |          EASY          |         Harmful        |

CSRF attacks in the past have been used to:

•	Steal confidential data. (https://www.darkreading.com/attacks-breaches/hacker-steals-data-on-18m-auction-customers-in-south-korea/d/d-id/1129325?)

•	Manipulate online surveys. (https://www.theregister.co.uk/2009/04/17/time_top_100_hack/)

•	Spread worms on social media. (http://techcrunch.com/2010/09/26/dont-click-the-wtf-link-on-twitter-unless-you-do-like-sex-with-goats/)

•	Install malware on mobile phones. (https://www.checkmarx.com/2014/11/06/samsung-csrf-vulnerability/)
It is hard to estimate the prevalence of CSRF attacks; often the only evidence is the malicious effects caused by the attack. CSRF is routinely described as one of the top-ten security vulnerabilities by OWASP.

## PROTECTION

Websites consist of a combination of client-side and server-side code. The client-side code is HTML and JavaScript that is rendered by and executed in the browser. This allows users to navigate to other URLs on your site, submit HTML forms to the server, and trigger AJAX requests via JavaScript. Your server-side code will intercept the data sent in the HTTP request, and act upon it appropriately.

These server-side actions can also be triggered by forged HTTP requests, unless you explicitly put in protective measures. A CSRF attack occurs when a malicious actor tricks a victim into clicking on a link, or running some code, that triggers a forged request. (This malicious code is typically hosted on a website owned by the attacker, on another domain – hence the “cross-domain” denomination.) Protecting against CSRF (commonly pronounced “sea-surf”) requires two things: ensuring that GET requests are side-effect free, and ensuring that non-GET requests can only be originated from your client-side code.

### REST

Representation State Transfer (REST) is a series of design principles that assign certain types of action (view, create, delete, update) to different HTTP verbs. Following REST-ful designs will keep your code clean and help your site scale. Moreover, REST insists that GET requests are used only to view resources. Keeping your GET requests side-effect free will limit the harm that can be done by maliciously crafted URLs–an attacker will have to work much harder to generate harmful POST requests.

### Anti-Forgery Tokens

Even when edit actions are restricted to non-GET requests, you are not entirely protected. POST requests can still be sent to your site from scripts and pages hosted on other domains. In order to ensure that you only handle valid HTTP requests you need to include a secret and unique token with each HTTP response, and have the server verify that token when it is passed back in subsequent requests that use the POST method (or any other method except GET, in fact.)

This is called an anti-forgery token. Each time your server renders a page that performs sensitive actions, it should write out an anti-forgery token in a hidden HTML form field. This token must be included with form submissions, or AJAX calls. The server should validate the token when it is returned in subsequent requests, and reject any calls with missing or invalid tokens.

Anti-forgery tokens are typically (strongly) random numbers that are stored in a cookie or on the server as they are written out to the hidden field. The server will compare the token attached to the inbound request with the value stored in the cookie. If the values are identical, the server will accept the valid HTTP request.
Most modern frameworks include functions to make adding anti-forgery tokens fairly straightforward. See the code samples below.

<b>Ensure Cookies are sent with the SameSite Cookie Attribute</b>

The Google Chrome team added a new attribute to the Set-Cookie header to help prevent CSRF, and it quickly became supported by the other browser vendors. The Same-Site cookie attribute allows developers to instruct browsers to control whether cookies are sent along with the request initiated by third-party domains.

Setting a Same-Site attribute to a cookie is quite simple:

<b>Set-Cookie:</b> CookieName=CookieValue; SameSite=Lax;

<b>Set-Cookie:</b> CookieName=CookieValue; SameSite=Strict;

A value of Strict will mean than any request initiated by a third-party domain to your domain will have any cookies stripped by the browser. This is the most secure setting, since it prevents malicious sites attempting to perform harmful actions under a user’s session.

A value of Lax permits GET request from a third-party domain to your domain to have cookies attached - but only GET requests. With this setting a user will not have to sign in again to your site if the follow a link from another site (say, Google search results). This makes for a friendlier user-experience - but make sure your GET requests are side-effect free!

### Include Addition Authentication for Sensitive Actions

Many sites require a secondary authentication step, or require re-confirmation of login details when the user performs a sensitive action. (Think of a typical password reset page – usually the user will have to specify their old password before setting a new password.) Not only does this protect users who may accidentally leave themselves logged in on publicly accessible computers, but it also greatly reduces the possibility of CSRF attacks.

## Code Samples
<b>Python - Django</b>

To enable CSRF protection in Django, configure your middleware appropriately. Then add anti-forgery tokens to your HTML forms in the following manner:

             <form action="." method="post">
                    {% csrf_token %}
             </form>  

Tokens can be checked using a pre-processor, or manually.

<b>Ruby - Rails</b>

Rails includes CSRF counter-measures out-of-the-box. Protecting against CSRF is usually as simple as adding the following snippet in your Rails controller:

             protect_from_forgery with: :exception

Rails will handle the rest of the logic – CSRF tokens will be included in any HTML form, and validated when they are received back in non-GET requests.

http://guides.rubyonrails.org/security.html#csrf-countermeasures

<b>Java</b>

OWASP has a standard library for CSRF protection in Java. 

https://www.owasp.org/index.php/Category:OWASP_CSRFGuard_Project

If you need stateless sessions review the link below: 

https://blog.jdriven.com/2014/10/stateless-spring-security-part-1-stateless-csrf-protection/

<b>C#</b>

OWASP has a standard library for CSRF protection in .NET.
https://www.owasp.org/index.php/.Net_CSRF_Guard

<b>Node</b>

The express/csurf library implements CSRF protection for Express. https://github.com/expressjs/csurf

<b>PHP</b>

OWASP has a description of how to implement CSRF protection in PHP.

https://www.owasp.org/index.php/PHP_CSRF_Guard


### Further Reading

https://www.acunetix.com/websitesecurity/csrf-attacks/?utm_source=hacksplaining&utm_medium=post&utm_campaign=articlelink

https://www.netsparker.com/blog/web-security/same-site-cookie-attribute-prevent-cross-site-request-forgery/