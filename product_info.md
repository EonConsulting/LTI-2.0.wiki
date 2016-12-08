The product_info element contains generic information about a given product (Tool or Tool Consumer) such as the product name and description.  Two products that belong to the same product family are regarded as different versions of the same product, and the version field within the product_info specifies exactly which version is being used for the current integration.   The product family is identified by a code that is unique within the namespace of some vendor.  In Figure 5.3, the product family is identified by the code “omega”,  and the vendor is identified by the code “lms.example.com”.    The vendor code must be globally unique.  As a best practice, this value should match an Internet domain name registered to the vendor.

Notice that the JSON snippet contains additional information about the vendor including the vendor’s name, description, website, and contact information.  It also contains a timestamp.  It is possible for multiple product profiles to encapsulate information about the same vendor.  The timestamp allows you to determine which vendor record is most current.

 { 

"product_name" :  {

"default_value" : "Omega LMS"

},

"product_version" : "2.3",

"description" : {

"default_value" : "Omega LMS is a fictitious Learning Management System"

},

"product_family" : {     

    "@id" : "http://toolprovider.example.com/vendor/lms.example.com/product/omega",

    "code" : "omega",

    "vendor" : {

      "code" : "lms.example.com",

"timestamp" : "2011-12-31T12:00:00",

      "vendor_name" : {

"default_value" : "LMS Corporation"

},

"description" : {

"default_value" : "LMS Corporation is a fictitious vendor of a Learning Management System"

},

"website" : "http://lms.example.com/sales",

"contact" : {

"email" : "support@lms.example.com"

}

}

} 

}