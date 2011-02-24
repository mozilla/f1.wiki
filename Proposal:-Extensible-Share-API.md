
Simple Human Accessible Resource Exchange (SHARE)
-------------------------------------------------

SHARE is a set of protocols and standards that enable humans to share resources
through their user agent and automated agents.

SHARE covers 3 primary areas:

* User Agent API for devices (web browsers, etc)
* Provider API (oauth based api endpoints)
* Discovery (XRD and XRD-Simple)

The **User Agent API** is meant to be an abstraction api for User Agents,
allowing content providers to develop against a built-in api. Content providers
do not need to be aware of what services a user has configured, allowing them to
use a single share button rather than the typical NASCAR interfaces. The user
agent will provide the customization for the user, allowing the user to only
see those services they use. User Agents that support extensibility may allow
extensions to override the default implementation (e.g. Firefox addons should be
able to replace a built-in implementation).

The **Provider API** allows user agent and other online applications to share
resources on the users behalf. Organizations like Twitter and Digg, or
agregation services like F1, would implement the Provider API and the XRD
Discovery mechanisms. The User Agent will use discovery to find the api
information necessary to send a share to the provider. The Provider API and the
User Agent API will support the same core arguments, both allowing for any
number of optional arguments to support enhanced sharing services.

**Discovery** defines XRD formats for finding what services and options are
supported by a share provider. The Discovery files can contain information on
optional properties that can be used with enhanced share services. A client that
can understand those optional properties can provide enhanced UI. An optional
push mechanism will be described seperately, providing a way for share providers
to request other services to run discovery on them.

Top Level Goals
=================

* Remove the need for NASCAR
* Respect end user privacy
* Enhance user choice
* Simplify sharing for both the developer and the end user.
* Provide the ability for applications to share resources, with human
  intervention, without the need to know what services the user prefers and
  without supporting many different standards.
* Provide the ability for applications to know that their resource was shared
* Provide the ability for the user to define an agent to share on their behalf
  in an automated fashion
* Support service business models without sacrificing functionality, user
  privacy and user ownership of data

Definitions
----------------

* Service Endpoint: a web site that implements the SHARE service endpoint api,
  examples of sites that may implement such api's include Twitter, Digg,
  Facebook, etc.
* User Agent: a web browser, cell phone, pda, other device, or cloud based
  service that operates on the users behalf.
* Content Provider: a web site that provides content which it would like users
  to share with their social graph.

Workflow Overview
--------------------------

End User Workflow
================

An end user wishing to share a resource on the internet with another user
or group of users would click on a button in the toolbar, or a button provided
within the web page.  This action would initiate a built in user interface
that is customized to their preferences of which services to share through.
Some fields may be prefiled based on data from the webpage.  The user may fill
in additional information, then click send to complete the share.

Content Provider Workflow
======================

Most content providers do not need to include any changes to their pages, the
User Agent will provide all necessary functionality.

Content providers that wish to customize the share data may do so by two
methods, one using the OpenGraph protocol, the other by using the User Agent
API. The User Agent API will create a button on the page at a specified location
on the page, allowing the content provider to include more than one share button
(e.g. one button per blog entry on a page).

When the user clicks the share button, the user interface will be prefilled with
data from the content provider. Upon completion of the share, the content
provider MAY receive a callback with some information about the share.

Service Endpoint Workflow
=====================

**TODO:**

* Do we need an endpoint workflow?

User Agent API
----------------------

User Agent Implementation Details
===========================

This specification attempts to leave implementation details to the developers,
however for clarity, some implementation functionality is described here.

While a user is browsing websites, a User Agent MAY detect via [Page Discovery]
that a site provides a SHARE endpoint service, and the User Agent MAY provide
the user an option to use that services. Otherwise, when a User Agent provides
the end user the ability to configure share services, it SHOULD run [Host
Discovery] on the service to get current detailed information about that
services endpoint.

If the User Agent provides some identity functionality (such as an OpenID login)
where it can get an id usable with webfinger, the User Agent MAY use [Personal
Discovery] to find the users prefered share services.

Share API
============

This API is meant to provide a standardized yet extensible API that any User
Agent can implement to provide a user oriented share service. The purpose is to
provide a common user experience for sharing links on the internet, whether
through a web browser, cell phone, pda or other User Agent. This API is meant to
be complimentary with the W3C Device API.

This API is experimental and provided to gather feedback from website authors
around potential social api's built into the web browser.

Goals
^^^^^^

* provide a single, simple api to content providers that want to implement
  customized share functionality within their website.
* provide the ability for a User Agents to provide a standardized user interface
  for sharing
* provide user-centric choice of what services they use to share
* where apropriate, allow for 3rd party extensions to override the
  default behaviour (e.g. a Firefox extension should be able to replace
  the backend implementation of the share api)
* provide the ability to have custom extensions to the share api that allow
  for enhanced functionality
* ability for the content provider to know their content was shared, how it was
  shared, who it was shared by. (The User Agent SHOULD provide the user the
  ability to avoid disclosing those details to the content provider, there is
  unfortunately no way to enforce this through a specification. Be Good, respect
  the user.)

Non-Goals
^^^^^^^^^^^

This API does not define:

* Specific User Agent implementation details
* Permissions interfaces
* Specific UI/UX

Navigator API
===========

Experimental API location:

**navigator.mozilla.labs.share(*data*, *options*)**

Finalized API location:

**navigator.services.share(*data*, *options*)**

When the share function is called, the User Agent will provide a user interface
allowing the user to select how they want to share the link. Defaults from the
parameters given to the share api will be auto-filled into the UI. If no
parameters are provided, the User Agent will auto-fill it's options as
appropriate for the page or selected content.

CORE Attributes
^^^^^^^^^^^^^^^^

**data**

The data argument is an object that can contain the following values:

* url: (required) fully qualified URL, defaults to document.URL
* title: (optional) string, defaults to document.title
* summary: (optional) string, defaults to null
* thumbnail: (optional) fully qualified URL to a publicly accessible thumbnail
  image, default is a thumbnail of the page
* type: (optional) string, valid values for medium are audio, image,
  video, news, blog and mult.
* shorturl: (optional) string, a shortened version of the url

**TODO:**

* Do we provide a mechanism to send an image to the share endpoint?

***optional properties***

The data argument MAY contain other attributes used by 3rd party
implementations of this api.

Two types of attributes include metadata and user provided data. All optional
attributes MUST be described via XRD (see Discovery later in this document). If
they are not, the User Agent MUST NOT pass the attributes through to a share
provider. A User Agent SHOULD pass through any metadata attributes if they are
described in XRD. A User Agent MUST NOT accept any values for user-data
attributes from a content provider. If a User Agent supports the user-data
attribute, it MUST provide a way for the user to define the value.

For example, a service provider may want a way for content provider to provide
tags on a share.  The tags would be meta data defined by the content provider
to be passed through to the service provider.  The User Agent MAY provide a way
for a user to contribute to or edit the tags.

Another example is that a service provider may want to allow a user to rate
a share with a value between 1 and 10.  If the content provider claims a rating
attribute of 10, it should ignored and MUST NOT be passed through to the service
provider.   The User Agent implementation MAY choose to support that option and
if they do, they MUST provide the user a way to set the value.

Examples of some 3rd party metadata options include:

* content: (optional) string, defaults to null
* updated: (optional) ISO 8601 date, defaults to document.lastModified
* published: (optional) ISO 8601 date, defaults to null
* author: (optional) string, defaults to null
* category: (optional) string, defaults to null

**options**

The options object parameter allows a User Agent implementation to recieve
specific configuration directives from the content provider. These options are
NOT passed through to a SHARE service provider. The options object parameter
supports the following default values, but may be extended for use by 3rd party
implementations (see below).  The only CORE option available is the callback.

* callback: A callback function that receives a result object that includes:
    * result: result object, null in error cases:
      * service: the service the user choose to share with
        (? privacy concerns here ?)
      * userid: the username or userid on the service that was shared to
        (? privacy concerns here ?)
    * error: error object, null if SUCCESS.


**Example usage**

```javascript
navigator.mozilla.labs.share({'title':'this is a test!',
    'url': 'http://shane.caraveo.com',
    'thumbnail':'http://www.gravatar.com/avatar/168d158bd7f3f8185d917b26bfce8ab3.png'},
    {'callback': myCallbackFn})

```
.

Service Endpoint
-----------------------

The SHARE endpoint is an OAuth protected resource that MUST support a CORE
set of functionality, and MAY support OPTIONAL service specific
functionality.  This document describes the CORE functionality and how
services may add OPTIONAL functionality. Automated discovery of OPTIONAL
functionality is covered in the server-discover section.

The intention with the service endpoint api is to maintain compatibility with
common social api's such as Portable Contacts and OpenSocial.

**TODO:**

* Is it oauth only? (I've written about non-oauth access below, similar to
  how Portable Contacts defines authorization)
* How do other protocols (e.g. OExchange) play a part in this or do they?

Invocation
=========

Sharing requests are made via HTTPS POST on a URL found via Discovery. This URL
SHOULD not be transient. Additional authentication information may be sent with
the request.

Authentication and Authorization
==========================

**TODO:**

* should we require oauth, should we allow http basic auth?
* example of oauth discovery for service providers

Delegated Authorization
^^^^^^^^^^^^^^^^^^^^^^^

Service endpoints that wish to use delegated authorization MUST support
OAuth Core 1.0 and OAuth Discovery.  Service endpoints MAY support additional
protocols for authorization.

Direct Authorization
^^^^^^^^^^^^^^^^^^^^^^^

Service endpoints whishing to provide direct authorization MUST support
HTTP Basic Authentication over HTTPS. Service endpoints MAY support additional
protocols for authorization. SHARE clients MUST NOT access direct authorization
unless it is over a secure chanel. Service endpoints using direct authentication
MUST supply this information as part of the Discovery mechanism.

Response Format
===============

The SHARE endpoint MUST support JSON and SHOULD support XML as response formats.
The response format should match that of the request Accept headers or a
*format* argument in the request. The endpoint MAY support other formats.

Error Codes
===============

The Service Provider MUST return a response code with every response. Response
codes are numeric and conform to existing HTTP response codes.

Request
===============

Endpoint Example URL: http://example.com/share

CORE Properties
^^^^^^^^^^^^^^^^^

Refer to the User Agent API CORE Properties, core properties for both the
user agent and the share endpoints are the same. The only additional CORE
property that service endpoints MUST support is 'to':

* to: (optional) string, a provider-specific delivery address, which may be an
  email address, username, group name or flag for personal "wall"

**TODO:**

* how do we handle "to" for different providers? Some may take usernames, others
group names or email addresses.

Optional Properties
^^^^^^^^^^^^^^^^^^^

An endpoint may support any additional parameters, however the endpoint MUST NOT
REQUIRE any properties beyond the CORE properties. See [optional properties] in
the User Agent section for more details on how optional properties are handled.


Discovery
----------------

**TODO:**

* provide XRD-Simple examples
* include examples specifying oauth and http auth

**NOTE:** The discovery section is gleefully plagiarized from the OExchange
discovery spec, with a couple small additions, specifically the optional
arguements and when done the XRD-Simple examples.

Discovery Overview
=================

User Agents will need to discover details about a SHARE service that an end user
may want to use so that it can make api calls to that service. A User Agent may
also want to discover whether an end user has advertised what share services
they prefer to use. The SHARE standard uses XRD Discovery to provide a mechanism
for User Agents to discover enough technicial details to support these two use
cases.

SHARE discovery relies on the XRD discovery mechanism, this documentation
does not document all aspects of XRD, only those that are specific to providing
XRD information for the SHARE specification. It defines four elements, with
related technical solutions:

* Target specification: how to specify the details of a particular Target,
  including the location of its share endpoint
* Host discovery: how to identify SHARE Providers available at a given
  host
* Page discovery: how to identify SHARE Providers suggested by a web page
* Personal discovery: how to identify SHARE Providers appropriate for an
  individual user

A SHARE service provider MUST support Host Discovery and a service Target XRD
file. A SHARE service provider MAY make use of Page Discovery. A SHARE service
provider is unlikely to support Personal Discovery, however an identity service
provider MAY provider Personal Discovery services for a user. 

Target Specification via the SHARE Providers XRD
========================================

Each target must be defined in an individual XRD file. SHARE leverages
standard XRD elements to convey all information. The XRD is defined as follows:

* The Subject of the document must be a navigable URL representation of the
  Target. This is used to globally and uniquely identify the Target, as well
  as to send users for reference as required.
* There must be a Link element of the relation type
  http://mozillalabs.com/xrd/share/0.1, whose href points to the
  target's share endpoint.
* There should be a Link element of the relation type icon, whose href
  points to an icon representing the target, designed to be rendered at
  16x16 pixels.
* There may be a Link element of the relation type icon32, whose href points
  to an icon representing the target, designed to be rendered at larger
  sizes, most typically 32x32.
* There must be a Property element of type vendor, whose content provides a
  human-readable name of the target vendor.
* There must be a Property element of type title, whose content provides a
  human-readable long title for the target.
* There must be a Property element of type name, whose content provides a
  human-readable short name of the target.
* There must be a Property element of type prompt, whose content provides a
  human-readable call to action for sending links to this target.
* Optional Provider-Specific arguments are defined with a Property element
  in XRD 1.0 or a Type element in XRD-Simple.

The Target XRD file may live at any location on a host, but SHOULD remain
consistent over time. Clients may refer to this XRD directly as the definitive
source for Target metadata. In addition, Host Discovery can be used to look up
the location of the Target's XRD document.

Example Provider XRD
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

An example of a target XRD file:

```xml
<?xml version='1.0' encoding='UTF-8'?>
<XRD xmlns="http://docs.oasis-open.org/ns/xri/xrd-1.0">
        
    <Subject>http://www.example.com/share</Subject>

    <Property 
        type="http://mozillalabs.com/xrd/share/0.1/prop/vendor">Examples Inc.</Property>
    <Property 
        type="http://mozillalabs.com/xrd/share/0.1/prop/title">A Share Service</Property>
    <Property 
        type="http://mozillalabs.com/xrd/share/0.1/prop/name">My Share Service Name</Property>
    <Property 
        type="http://mozillalabs.com/xrd/share/0.1/prop/prompt">Share through my service</Property>
    
    <!-- example optional provider-specific argument -->
    <Property 
        type="http://mozillalabs.com/xrd/share/0.1/prop/option/meta">category</Property>
    <Property 
        type="http://mozillalabs.com/xrd/share/0.1/prop/option/user">rateing</Property>

    <Link 
        rel= "icon" 
        href="http://www.example.com/favicon.ico"
        type="image/vnd.microsoft.icon" 
        />

    <Link 
        rel= "icon32" 
        href="http://www.example.com/favicon32.png"
        type="image/png" 
        />

    <Link 
        rel= "http://mozillalabs.com/xrd/share/0.1" 
        href="http://www.example.com/share.php"
        type="text/html" 
        />
</XRD>
```

Provider specific options
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

There are two types of provider specific options, meta data, defined with the
http://mozillalabs.com/xrd/share/0.1/prop/option/meta uri, and user data defined
with the http://mozillalabs.com/xrd/share/0.1/prop/option/user.  Meta data is
meant to be content provider meta data describing the shared information.  User
data is meant to be an option that requires user input.

Service providers MUST NOT require service specific options in the share api,
they exist for providing enhanced share functionality.

ALL Service providers MUST support the CORE api properties, thus they do not
need to be specified in the XRD file.

See the optional properties under CORE Attributes for further information.

Internationalization of the Target XRD
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The Target XRD contains strings intended for display to users. In some cases the
target may wish to express these strings, such as the action prompt, in various
languages. This is supported through the use of the standard xml:lang attribute,
which can be included as an attribute on the associated Property element.

Multiple instances of the particular Property element may be included, each with
a unique language indicator. In such cases, there MUST be one of each element
with no lang attribute, indicating the "default", and this element SHOULD be the
first such element in the XRD to simplify default parsing.

This attribute is intended to be used in standard fashion, with values
corresponding to RFC 4646.

Host Discovery
==============

An Internet host that contains an SHARE Target SHOULD support the following
Discovery mechanism, to allow clients to locate Targets by host name alone:

* For each Target, there MUST be an individual Target XRD file that
  describes its share-related capabilities. Again, this document can
  technically live anywhere on the host.
* The host must include a reference to the target XRD(s) inside its
  .well-known/host-meta XRD document.

When a client wishes to discover available SHARE targets on a given host, it
looks up the .well-known/host-meta resource, parses for referenced XRDs for each
target, then loads those XRD documents to determine the details of each target,
including their share endpoints.

The /.well-known/host-meta Document
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The /.well-known/host-meta resource is an XRD document that describes services
available on the host (as defined here), and is available via simple HTTP
request. If the host does not already contain such a resource for other
purposes, this is an opportunity to create one.

The resident-target Relation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Within host-meta, SHARE targets are identified withLink elements of the
http://mozillalabs.com/xrd/share/0.1/resident-target relation type. The href
attribute of the relation must be the location of the target-specific XRD
descriptor.

Example host-meta XRD
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

An example of the relevant Link element required within a host-meta resource to
identify the location of a target's XRD descriptor:

```xml
<Link 
    rel="http://mozillalabs.com/xrd/share/0.1/resident-target" 
    type="application/xrd+xml"
    href="http://www.example.com/xrd/share.xrd" >
</Link>
```

A complete host-meta resource, therefore, might look like the following:

```xml
<?xml version='1.0' encoding='UTF-8'?>
<XRD xmlns='http://docs.oasis-open.org/ns/xri/xrd-1.0' 
    xmlns:hm='http://host-meta.net/xrd/1.0'>
    <hm:Host>www.example.com</hm:Host>

    <Link 
        rel="http://mozillalabs.com/xrd/share/0.1/resident-target" 
        type="application/xrd+xml"
        href="http://www.example.com/xrd/share.xrd" >
    </Link>

</XRD>
```

Detailed Target Discovery Flow
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The exact flow of a client attempting to discover SHARE compatibility of a
given host must be:

1. Request the host's host-meta resource, following redirects as necessary,
   at http://hostname/.well-known/host-meta. Follow standard host-meta rules
   when doing so.
2. Look for any Link elements that use the
   http://mozillalabs.com/xrd/share/0.1/resident-target relation type. Each such
   Link's href is the location of a specific target's XRD document.
3. Request each Target's XRD document.
4. Inspect the XRD, obtaining metadata about the target, including its share
   endpoint (a Link with a http://mozillalabs.com/xrd/share/0.1
   relation).


Page Discovery
================

It is possible for a web page to suggest to a user agent that a related Target
is available. For example, the pages of a social networking site might include
references to a Target that allows users to post content into that network.
Pages do this by including an HTML/XHTML link tag that points to the XRD for a
related target. The presence of this tag indicates to the user agent that there
is a Target related to this content, and where to locate the XRD document that
describes that Target in detail.

Link Elements and the related-target Relation Type
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Link elements of relation type http://mozillalabs.com/xrd/share/0.1/related-target
point, via their href attribute, to the XRD document of the Target that is
related to the page on which the Link is located.

For example, a link tag like the following may appear in the head of the page:

```xml
<link rel="http://mozillalabs.com/xrd/share/0.1/related-target"
      type="application/xrd+xml"
      href="http://www.example.com/xrd/share.xrd"/>
```

Personal Discovery
==================

PROPOSED METHOD

**TODO:**

* This section is a left-over from the OExchange spec, it has issues such as a
  dependency on XAuth and the requirement for a user to make public what
  services they use. We still should have a personal discovery mechanism defined
  for SHARE.

An Identity provider may support webfinger and Personal Discovery. This section
defines how to include the SHARE information in a users personal XRD file. A
User Agent can discover what a users prefered share services are if this file is
discoverable.

A Content Provider that chooses to bypass the User Agent implementation and call
service endpoints directly would benefit from personal discovery as well, by
being able to show only those services a user defines. However, this particular
use case is better handled by using OExchange.

Tools that facilitate end-user sharing and link-sending require a means to
provide a personalization mechanism. Presenting the user with too many options,
or with options that are not appropriate to them (commonly referred to as "the
Nascar problem"), significantly reduces their use in general. This problem
increases dramatically if services are able to, via SHARE Discovery
mechanisms, dynamically make themselves available without any prior integration.
This specification approaches this problem in two parts:

* Temporal, single-machine user state: the notion of which services, in
  which priority order, a user is engaged with at any given moment. This is
  typically handled through tool-specific implementations, and potentially
  moving forward with shared-storage approaches such as XAuth. Depending on
  the specific means used, SHARE integrates in different ways. With a
  shared-storage, hostname-based model such as that used by XAuth, for
  example, the hostnames reported can be used in a Host Discovery flow and
  be treated as formal Targets.
* Long-term public expression of a user's "preferred" services: the idea
  that a user should be able to express, in a public way, the services that
  they use on the web, to encourage sources and sharing tools to prioritize
  those on their behalf. SHARE proposes that this occur via a user's
  personal XRD. The personal XRD can be obtained via WebFinger and
  potentially other means. 

Personal XRDs and the user-target Relation Type
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To indicate a preference for certain SHARE Targets, a user's personal XRD
should include a Link element of the
http://mozillalabs.com/xrd/share/0.1/user-target relation type. The href
attribute of this link MUST be the location of the Target's XRD resource.

For example, an individual XRD may contain the following Link element:

```xml
<Link 
    rel="http://mozillalabs.com/xrd/share/0.1/user-target" 
    type="application/xrd+xml"
    href="http://www.example.com/xrd/share.xrd" >
</Link>
```

Example Personal Discovery Flow: WebFinger
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

As an example, WebFinger can be used to locate a personal XRD, which expresses
the users preferred SHARE services. The exact flow in this case is as
follows:

1. Per WebFinger protocol, look up the individual XRD of a user given their
   email address.
2. Look for any Link elements that use the
   http://mozillalabs.com/xrd/share/0.1/user-target relation type. Each such
   Link's href is the location of a specific target's XRD document.
3. Request each Target's XRD document.
4. Inspect the XRD, obtaining metadata about the target, including its share
   endpoint (a Link with a http://mozillalabs.com/xrd/share/0.1
   relation).

This indicates that this user uses the Target described by a given XRD document.


Credits
-----------

Much of the SHARE api's are based on or influenced by existing api's such as
OExchange and ShareThis.  SHARE Discovery is heavily based on OExchange and the
documentation for Discovery starts from the same documentation found in the
OExchange specification.  Portable Contacts was refered to for documentation
around authorization.

License
-----------

**TODO:**

* which license for this documentation, MPL | MIT | BSD | Other?

Contributors
------------------

Beyond the credits due to other specificiations and their authors, contributors
to the SHARE protocol includes:

* Shane Caraveo, Mozilla Messaging
* ...

References
----------------

* [[OAuth Core 1.0.|http://oauth.net/core/1.0]], OAuth Core Workgroup
* [[OAuth Discovery 1.0.|http://oauth.net/discovery/]], Eran Hammer-Lahav, E.
* [[XRDS-Simple 1.0.|http://xrds-simple.net/core/1.0/]], Hammer-Lahav, E.
* [[Webfinger|https://code.google.com/p/webfinger/wiki/WebFingerProtocol]]
* [[Extensible Resource Descriptor (XRD) Version 1.0|http://docs.oasis-open.org/xri/xrd/v1.0/xrd-1.0.html]], Oasis
* [[Web Host Metadata|http://tools.ietf.org/html/draft-hammer-hostmeta-06]], Eran Hammer-Lahav, E.
* [[OpenGraph|http://opengraphprotocol.org/]]
* [[OEmbed|http://www.oembed.com/]]
* [[OExchange|http://www.oexchange.org/spec/]]
* [[ShareThis API|http://blog.sharethis.com/faq/developers-faq/sharethis-api/]]
* [[Portable Contacts|http://portablecontacts.net/draft-spec.html]]
* [[W3C Device API|http://www.w3.org/2009/dap/]]
[[[[Page Name]][[[[Page Name]][[Page Name]]]]]]