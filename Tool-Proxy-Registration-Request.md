This message initiates the Tool Proxy Deployment workflow within the Tool Provider as described in Section 6.1. In addition to the common parameters described in Section 4.1, the Tool Proxy Registration Request includes the following additional parameters.

reg_key=869e5ce5-214c-4e85-86c6-b99e8458a592                                                                                             (Required)

reg_password=918283799228bbejsdh999288                                                                                                        (Required)

The Tool Consumer generates a set of credentials (key and password) that the Tool Provider uses to register a new Tool Proxy within the Tool Consumer.  These credentials are valid for one use only, and they expire after a short time, typically about one hour.  When the Tool Provider posts a new Tool Proxy to the Tool Consumer, these parameters are used as the oauth_consumer_key and oauth_consumer_secret respectively to digitally sign the HTTP request in accordance with the OAuth protocol.   The Tool Consumer may use the reg_key as the GUID for the new Tool Proxy, but there is no requirement to do so.   The reg_password is valid for one use only.  Any attempt to use the key and password again after a successful submission should result in a failure with a 401 (Unauthorized) status code.

tc_profile_url= https:// lmsng.school.edu /ToolProxy/869e5ce5-214c-4e85-86c6-b99e8458a592           (Required)

This URL specifies the address where the Tool Provider can retrieve the Tool Consumer Profile.   This URL must be retrievable by a GET request by the Tool Provider.  If the URL is protected from retrieval in general, the Tool Consumer must append the necessary parameters to allow the Tool Provider to retrieve the URL with nothing more than a GET request.  It is legal for this URL to contain a security token that is changed for each ToolProxyRegistrationRequest so the Tool Provider must retrieve the tc_profile_url on each request.

launch_presentation_return_url=http://lmsng.school.edu/admin/continue_proxy.php                              (Required)

The Tool Provider redirects the user's browser back to this URL when it has completed its part of the tool deployment process.  The Tool Provider should redirect to this URL regardless of whether the deployment process succeeds or fails.  In addition to the log and message parameters (described above for the Basic LTI Launch Request message type) the Tool Provider appends the following HTTP query parameters

                status=success | failure

                tool_proxy_guid=<globally unique identifier for the Tool Proxy>

where the value for the tool_proxy_guid parameter is given by the return value from the Tool Proxy creation request  if the operation was successful.  Typically, this action redirects the administrator’s browser to the Tool Console within the Tool Consumer system where the Tool Proxy can be made available.

 

Message Type

ToolProxyRegistrationRequest

Required Parameters

lti_message_type, reg_key, reg_password, tc_profile_url, launch_presentation_return_url

Recommended Parameters

launch_presentation_document_target, launch_presentation_height, launch_presentation_width, user_id, roles

Optional Parameters

launch_presentation_css_url, launch_presentation_locale