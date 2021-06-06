# What this repository does
1. Automates OTP read from the SMS after the token expires.
2. Randomly chooses one of the available slots instead of waiting for input from the user.
3. Reduces the polling wait to optimize on the polling frequency (hence the name bombardier)
   <img src="https://user-images.githubusercontent.com/83712877/117467267-290fd200-af71-11eb-8461-d6e253c183d7.png" />

## How it works via IFTTT app on Android
1. https://ifttt.com/ is used to create a SMS trigger. The trigger happens when the OTP SMS is received
2. The trigger sends the text of the SMS to a REST service, I have used a free service which needs 0 setup for a shared storage

## How it works via CoWIN OTP Retriever app on Android
1. The [CoWinOTPRetriever Android app](https://github.com/bombardier-gif/covid-vaccine-booking/releases/latest/download/CoWinOtpRetreiver.apk) has been created to automatically read the OTP SMS and then send it to the shared storage
2. You only need to install and start the app, enter your CoWIN registered phone number, and then start the OTP listener.

## How it works via Shortcuts app on iOS
1. [Shortcuts app](https://apps.apple.com/us/app/shortcuts/id915249334) is used to create an SMS trigger. The trigger happens when the OTP SMS is received
2. The trigger sends the text of the SMS to a REST service, I have used a free service which needs 0 setup for a shared storage

## In Parallel
1. The script runs continuously to poll (same logic as the original repository)
2. Whenever the OTP expires, an OTP is requested
3. When the OTP SMS is received on the **Android**, phone, the above logic triggers to store the OTP SMS in the shared storage. On **iOS**, when the OTP SMS is received, the above logic triggers a notification which the user has to long press and confirm after which the OTP is stored in shared storage
4. The script polls the shared storage to get the OTP
5. Once the OTP is received, the polling resumes
6. If a free slot is found, rather than waiting for an input, it randomly chooses a slot and attempts to book
