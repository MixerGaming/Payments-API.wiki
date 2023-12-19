This documentation is aimed at integrating the payment gateway through the endpoints provided by MixerGaming. Authentication is done through oAuth2.

### Flow chart

The flowchart shows the main functions of the Payment Methods API.

Basically the API works as follows:

1. An access token is obtained.
2. You make a deposit or withdrawal.
3. Notification of the deposit or withdrawal is sent to the client.

Other data or configuration endpoints will always request the access token.

![flow-chart](https://github.com/MixerGaming/Payments-API/assets/151673477/9cd14193-e49b-4eb2-9c27-19e3a327e077)
