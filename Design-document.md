# Endpoints that will be available

Definition of endpoint: a URL at which a functionality is mounted that returns HTTP data

See [HTTP message body on Wikipedia](https://en.wikipedia.org/wiki/HTTP_message_body) for more information about HTTP data.

The project defines endpoint URLs as relative to a WSGI program hosted on a web server. A WSGI program uses source code to convert business logic to a particular functionality

See [Web Server Gateway Interface on Wikipedia](https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface) for more information about what WSGI is.

See [Business Logic on Wikipedia](https://en.wikipedia.org/wiki/Business_logic) for more information about business logic.

The project defines business logic as activities that need to occur utilizing a particular item in order to fulfill institutional requirements.

The project defines an item as a single file that may have 1 or more versions that may be present on-disk or generated dynamically on-demand by client.

See [Computer file on Wikipedia](https://en.wikipedia.org/wiki/Computer_file) for more information about what a computer file is.

The project defines client as either

- an individual sitting in front of a computer clicking on a link in a program (either email, web browser, et cetera) with the express intent of being able to view a particular item.
- a program running on a server requesting an item. This program may be acting on behalf of a human individual or as part of another program.

See [Wikipedia about client computer](https://en.wikipedia.org/wiki/Client_(computing)) for more information about client computing.

Also see [Wikepedia about client user](https://en.wikipedia.org/wiki/User_(computing)) for more information about what is a computer user.

# Endpoint construction

Every endpoint will consist of the following parts
- a forward slash which is the WSGI root
- an identifier which abides by a supported identifier specification and uniquely locates a particular item
- a context which identifies some functionality which can be requested for a particular identifier
- optionally a second slash which is the divider between the context and any optional sub-context
- optionally a sub-context which is a more precise functionality that can be requested on a particular identifier in a particular context

This document will display endpoints like this example: /[identifier]/ocr/jej

/ = a stand-in for the WSGI root
[identifier] = should be read as insert the identifier here (do not include square brackets).
/ocr/jej = the rest of the endpoint consisting of context and subcontext

1. /[identifier]/stat = the only context guaranteed to exist on every valid identifier. Its functionality is to produce a listing of other supported contexts. (basic)
2. /[identifier]/jpg?width=[number_1]&height=[number_2] = a context that returns a jpg representation of the item [identifier]

In this case a request is being made for a jpg that a width defined as [number_1] and a height defined by [number_2]. If you do not use these parameters, sensible defaults will be used in the functionality. Comment (CB): If only
one parameter is provided (e.g., width), the other should be generated proportionately with respect to the original image being resized; i.e., a 2x3 image should remain 2x3, e.g., 1x1.5.

See https://en.wikipedia.org/wiki/Query_string for a description of URL parameters.

3. /[identifier]/tif = a context that returns a tif representation of the item [identifier] (basic)
4. /[identifier]/metadata = a context that returns descriptive metadata. Descriptive metadata is most often human created or curated. (basic)

In endpoints 1-4 the contexts are either /stat, /jpg, /tif, or /metadata.

The project defines descriptive metadata as a description of the intellectual unit represented by an item.

5. /[identifier]/ocr/limb = a context and sub-context that returns LIMB representation of the item [identifier] (basic)
6. /[identifier]/ocr/pos = a context and sub-context that returns POS representation of the item [identifier] (basic)
7. /[identifier]/ocr/jej = a context and sub-context that runs the OCR data in the format required for the Campus Publication website and the Internet Archive BookReader program (advanced)

In endpoints 5-7 the context is ocr. The sub-context is either /limb or /pos or /jej.

8. /[identifer]/jpg/technical_metadata = a context and sub-context that returns technical metadata about the jpg representation of item [identifier] (basic)
9. /[identifier]/tif/technical_metadata = a context and sub-context that returns technical metadata about the tif representation of item [identifier] (basic)

In endpoints 8 and 9 the context is either jpg or tif. The sub-context is /tech_metadata. 

The project defines technical metadata as information pertaining to byte representation of intellectual units in various file formats

10. /[identifier]/pdf = a context that returns an Adobe PDF representation of the item [identifier] (basic)

In endpoint 10 the context is pdf.

In the above 10 endpoints, any endpoint marked as basic will be available in the demonstration/prototype. Any endpoint marked advanced would not be included in the prototype but would be developed before it goes into production.

DISCLAIMER: the following information is meant for developers utilizing this API. If this does not describe you use of the system, please skip down to the phrase "END OF TECHNICAL DOCUMENTATION

BEGIN TECHNICAL DOCUMENTATION

In the following documentation when endpoints return JSON output that output is described and bounded by a JSON Schema document as provided in the endpoint specific documentation in order to assure uniform outputs. The documentation for JSON Schema can be found at www.json-schema.org. 

1. /[identifier]/jpg returns byte stream of jpg representation of intellectual unit as http response

This may be generated dynamically from tif representation of intellectual unit.

2. /[identifier/tif returns byte stream of tif representation of intellectual unit as http response
3. /[identifier]/pdf returns byte stream of Adobe PDF representation of intellectual unit as http response
4. /[identifier]/tif/technical_metadata
5. /identifier]/jpg/technical_metadata

endpoints 4 and 5 return JSON data adhering to the following schema. 

```
{
    "$schema": "http://json-schema.org/draft-04/schema#",
    "type": "object",
    "properties": {
        "width": {"type": "string"
                  "pattern": "^[0-9]+$"},
        "height":  {"type": "string"
                  "pattern": "^[0-9]+$"}
    },
}
```

6. /[identifier]/ocr/limb returns byte stream representation of LIMB OCR data of a tif representation for a particular intellectual unit

 TODO find url defining LIMB Specification and insert it here

7. /[identifier/]/ocr/pos returns byte stream representation of POS OCR data of a tif representation for a particular intellectual unit

 TODO find definition of POS OCR data and insert it here

8. /[identifier]/ocr/jej 

 TODO ask John Jung what this format is. link specification document.

9. /[identifier]/jpg returns a byte stream representation of the intellectual unit as a jpg


REFERENCES:
- [JSON Schema Website](http://json-schema.org/)
- [JSON Schema Core Documentation](http://json-schema.org/latest/json-schema-core.html)

END OF TECHNICAL DOCUMENTATION
