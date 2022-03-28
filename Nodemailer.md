# Nodemailer

## How to use:

**Create transport, here you can see where it will be send from, you need things like a user, pass, service and you can add more. But for now we used Service, User and Pass.**

* Service -> hotmail, This is the service that we are using, could have been gmail or outlook aswell
* Auth -> user -> the user is the email adress it was send from, in this case the email is in our .env file
* Auth -> pass -> the password of the user, in this case the pasword is in our .env file

**Transporter Sendmail, This is where the content of your mail will stand. You can add html code, a bit of javascript and css. You can add things like From, To, Subject, html and many more. But for now we have used From, To, Subject, html**

* From -> This is the same as the Auth -> user, the mail will be send from this email.
* To -> This is the email it will be send to (the new user who wants to register).
* Subject -> Sort of like a title of the email.
* html -> here you can add the content that you like. In our case we have added some things like the email and password of the registered user

`controllers/post/onPostRegister.js`
```javascript
let transporter = nodemailer.createTransport({
			service: 'hotmail',
			host: '',
			port: 587,
			secure: false, // true for 465, false for other ports
			auth: {
				user: process.env.MAIL, // generated ethereal user, email waarvan het verstuurd wordt
				pass: process.env.NODEPASS // generated ethereal password, wachtwoord van het bovenstaande emailadres
			},
		})
		let url = 'http://localhost:1337/login'
		if(process.env.PRODUCTION) {
			url = ''//heroku url
		}
		await transporter.sendMail({
			from: `"Pokemon Match 🔥" <${process.env.MAIL}>`, // sender address
			to: req.body.email, // list of receivers
			subject: 'Welcome to Pokemon Match!', // Subject line
			//text: 'Hello world?', // plain text body
			html: `<h1>Hello ${req.body.name}</h1>
			<h2>Thanks for signing up!</h2>
			<p> You can now <a href="${url}">login here!</a></p>
			<p> Here is your login information: </p>
			<ul>
				<li><b> Email: </b> ${req.body.email}</li>
				<li><b> Password: </b> ${req.body.password} </li>
			 </ul>
			 <p> Enjoy your time and have fun! </p>
			` // html body
		})
```

## Here you can see how it looks like when the user receives an email.

![afbeelding](https://user-images.githubusercontent.com/45555455/160389720-c1ddf0f8-1e20-4a8f-82af-bdbb6bd213e9.png)

_PS: If you can't see it maybe look in your spam folder ;)_
