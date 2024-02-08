#### Lavalink nodes are defined in `src/config.ts` under the `poruNodes` variable (see image below)<br>

![obraz](https://github.com/Reishimanfr/The-World-Machine-Bot/assets/92938606/99eb3483-ab85-4772-814b-69125018f7c4)

To define a new lavalink node prepare your lavalink server `password` and `port`.<br>
Next, go to the `src/config.ts` file and create a new object (defined by `{}`) inside the array (see image below)
> Don't freak out about the error that appears after creating the object, that's normal typescript behavior meant to protect you from making mistakes

![obraz](https://github.com/Reishimanfr/The-World-Machine-Bot/assets/92938606/2662b626-bc70-4887-8bd8-3cb53d72442e)

Next, add all of these keys to the object below:

![obraz](https://github.com/Reishimanfr/The-World-Machine-Bot/assets/92938606/c6a4c533-677e-4597-9b29-554c7a483554)

Fill the object with correct values (so for example set the `port: 1234` to your actual lavalink's server port)<br>
And that's it! You should be ready to run the app.