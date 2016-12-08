lti_message_type=basic-lti-launch-request | ToolProxyRegistrationRequest 
(Required)
This indicates the type of the message.  This allows a Tool Provider to accept a number of different LTI message types at the same endpoint. 
 

lti_version=LTI-2p0 (Required)
This indicates which version of the specification is being used for this particular message. This parameter is required in all messages.

 

user_id=0ae836b9-7fc9-4060-006f-27b2066ac545 (Optional)
Uniquely identifies the user. This should not contain any identifying information for the user.  Best practice is that this field should be a Tool Consumer-generated long-term “primary key” to the user record – not the “logical key". 

 

roles=Instructor (Optional)
A comma-separated list of URI values for roles.  If this list is non-empty, it should contain at least one role from the LIS System Role, LIS Institution Role, or LIS Context Role vocabularies (See Appendix A).  The assumed namespace of these URIs is the LIS vocabulary of LIS Context Roles so Tool Consumers can use the handles when the intent is to refer to an LIS context role.  If the Tool Consumer wants to include a role from another namespace, a fully-qualified URI should be used.  Usage of roles from non-LIS vocabularies is discouraged as it may limit interoperability.

 

launch_presentation_locale=en-US (Optional)
Language, country and variant as represented using the IETF Best Practices for Tags for Identifying Languages (BCP-47) available at http://www.rfc-editor.org/rfc/bcp/bcp47.txt

 

launch_presentation_document_target=iframe (Recommended)
The value should be either ‘frame’, ‘iframe’ or ‘window’.  This field communicates the kind of browser window/frame where the Tool Consumer has launched the tool.

 

launch_presentation_css_url= (Optional)
This is a URL to an LMS-specific CSS URL.  There are no standards that describe exactly what CSS classes, etc. should be in this CSS.  The Tool Provider should send its standard CSS URL that it would apply to its local tools.  The Tool Consumer should include styling for HTML tags to set font, color, etc and also include its proprietary tags used to style its internal tools.

In the absence of  a cross-LMS standard for CSS classes to allow a tool to look "built-in" with only one set of markup, the launch_presentation_css_url gives Tool Providers a chance to adapt their look and feel across LMS systems to some degree.

 

launch_presentation_width=320 (Recommended)
The width of the window or frame where the content from the tool will be displayed.

 

launch_presentation_height=240 (Recommended)
The height of the window or frame where the content from the tool will be displayed.