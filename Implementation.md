### lti_oauth_hash_message_security Profile


The OAuth security is a security mechanism designed to protect POST and GET requests.  This section only applies to protecting launch and other messages that are being serialized and sent using POST.

The OAuth website [OAuth, 10] contains the specification for OAuth 1.0 and sample source code for implementing OAuth security.  OAuth 1.0 specifes how to construct a base message string and then sign that string using the secret.  The signature is then sent as part of the POST request and is validated by the Producer using OAuth.

Per the OAuth specification, the signing process produces a number of values that are to be added to the launch request including the oauth_consumer_key: