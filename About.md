Welcome to the Airbnb-Stay-API-And-Web-App!

This project started when I had to use Airbnb to find housing for my summer internship in DC. I realized that there was a lot of information that is hidden from users about the stay, and I decided I wanted to change that. First, Airbnb hides the exact location of the host, which does aid in privacy in security, but sometimes this is important when deciding which place is best for your. Also, I developed a rent estimation algorithm that uses Zillow, Redfin, other APIs, and public data to estimate how much a host pays to run their Airbnb to determine how "fair" the stay price is for a user.

Throughout this process, I've learned a lot about modern frameworks and technologies including but not limited to using APIs, developing an API and web app with Flask, and refining my skills with Python, Selenium, HTML, CSS, Javascript, JQuery, and responsive design.

Although I deployed the project here: [`http://ryanbordo.pythonanywhere.com/`](http://ryanbordo.pythonanywhere.com/) , it is not functional on this site, as the selenium webscraper could not work effectively and for free on pythonanywhere, so I've shown its functionality below.

The Flask app doubles as both an API and web app. On the home page is the easy to use web app:

![image](https://github.com/ryanbordo/Airbnb-Stay-API-And-Web-App/assets/61034123/d3695306-9d85-4e12-abcd-3d2095780dac)

![image](https://github.com/ryanbordo/Airbnb-Stay-API-And-Web-App/assets/61034123/e0ddced3-ffa0-459c-a4ae-e0e606cebaf3)

![image](https://github.com/ryanbordo/Airbnb-Stay-API-And-Web-App/assets/61034123/f338a7cb-46d5-4fae-a6c5-63f7ddf421a0)

This also returns the most recent search at the top, right under the search bar, with relevant error messages:

![image](https://github.com/ryanbordo/Airbnb-Stay-API-And-Web-App/assets/61034123/b04ea651-38b9-487f-8ada-97064c6bbae2)

The web app also features responsive design for mobile/narrow users:

![image](https://github.com/ryanbordo/Airbnb-Stay-API-And-Web-App/assets/61034123/c9525bcd-a07b-4124-ba9e-449ab3f1cc62)

The API can be used similarly and provides the same information as the web app at the path 'home/airbnb-API' and takes the argument 'url' which requires an encoded url (although may work without encoding depending on the browser):

ex. http://.../airbnb-API?url=...

replacing the two ... with the host + domain name and airbnb url respectively

![image](https://github.com/ryanbordo/Airbnb-Stay-API-And-Web-App/assets/61034123/31ef65fa-225e-4731-b11e-6f1b9e8e2cbf)





