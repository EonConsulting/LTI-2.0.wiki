Tool Proxy The two parties in an LTI integration (Tool and Tool Consumer) may exchange information about themselves in the form of Product Profiles. These profiles, together with security details, are aggregated to create an integration contract known as a Tool Proxy.  Figure 5.1 illustrates the top-level structure of a Tool Proxy.



{

  "@context" : "http://purl.imsglobal.org/ctx/lti/v2/ToolProxy",

  "@type" : "ToolProxy",
  "@id" : "http://lms.example.com/ToolProxy/869e5ce5-214c-4e85-86c6-b99e8458a592",

"lti_version" : "LTI-2p0",

"tool_proxy_guid" : "e8359010-009f-11e1-be50-0800200c9a66",

"tool_consumer_profile" : {  },

"tool_profile"          : {  },

"custom"                : {  },

"security_contract"     : {  }

}

 