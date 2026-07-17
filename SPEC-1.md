> **Warning!** Specification is incomplete and is not ready to be implemented. It is missing core components!

# Anti-HTTP Transfer Protocol Spec
Version **1**

> **Note:** Table of Contents is optimized for exploration in-order!

## 1. Intro

- [Goals](#goals)
- [Non-goals](#non-goals)
- [Terminology](#terminology)

## 2. Transport

- [TCP](#tcp)
- [Default port](#default-port)

## 3. Encoding

- [UTF-8](#utf-8)
- [Big-endian integers](#big-endian-integers)
- [Length-prefixing](#length-prefixing)
- [Reqres structure](#reqres-structure)
- [Reqres identifier](#reqres-identifier)
- [Web request structure](#web-request-structure)
- [Web response structure](#web-response-structure)

---

### Goals

**AHTP** aims to compact and optimize web requests and responses for machines! HTTP has its place with simple parsers and human readability, but the network load is too heavy for most peoples' tastes.

---

### Non-goals

Human readability is one of the lowest priorities this protocol holds, but consistency can help if the human is using a hex editor. **AHTP** prefers length-prefixed data to keep consistency in-line, which you can read more about below.

---

### Terminology

| Word            | Description                                                                                              | Is custom? |
|-----------------|----------------------------------------------------------------------------------------------------------|------------|
| Reqres          | Set of controlled data sent between the server and client, prefixed by a single-byte identifier of sorts | Yes        |
| Web request     | Reqres containing the details of a request, which instructs the server and/or affects the response       | No         |
| Web response    | Reqres containing the details of a response, which may instruct the client and/or affect future requests | No         |
| Length-prefixed | Data prefixed by an unsigned 32-bit integer, defining a previously unknown length/size                   | No         |
| Port            | An unsigned 16-bit integer defining where a server sits on your local network                            | No         |
| UTF-8           | Popular text encoding seen nearly everywhere in modern computing                                         | No         |

---

### TCP

**TCP** is an extra layer between a protocol and the internet which ensures almost zero data is lost, corrupted, or re-ordered. **AHTP** utilizes **TCP**, as most web-oriented content requires absolute perfection! This is standard choice, and refusing it will result in high data loss rates and/or unexpected reordering.

---

### Default port

> See [Terminology](#terminology) above for help with unfamiliar words and/or usages such as Port.

Each server is recommended to host on port 8240, as a result of unimportant reasons. This is agreed upon to ensure cleaner addresses, but is not required or enforced!

---

### UTF-8

> See [Terminology](#terminology) above for help with unfamiliar words and/or usages such as UTF-8.

If a text field exists and is outside of the reqres body, **UTF-8** encoding is strongly enforced to ensure compatibility! There are zero exceptions to this rule, as mixing other encodings increase parser complexity for seemingly no reason.

---

### Big-endian integers

Due to former experience with Java's DataOutputStreams, big-endian integers were chosen. They are standard in networking and are very commonly implemented, so it's **strongly strongly** enforced!

Some examples of an unsigned big-endian 32-bit integers are shown below:

```arm
[00][00][00][01]  ; bytes for 1
[00][00][01][00]  ; bytes for 256
[00][00][7F][00]  ; bytes for 32,512
[FF][00][00][00]  ; bytes for 4,278,190,080
```

---

### Length-prefixing

> See [Terminology](#terminology) above for help with unfamiliar words and/or usages such as length-prefixed.

Web-oriented content is usually dynamic, where the length/size is not known beforehand. To discover these lengths/sizes, a proper **AHTP** implementation should implement length-prefixing! This term is defined above.

Some examples of length-prefixing are shown below:

```
[name-length][...name-bytes]
[last-length][...last-bytes]
```

---

### Reqres structure

> See [Terminology](#terminology) above for help with unfamiliar words and/or usages such as reqres.  
> See [Reqres identifier](#reqres-identifier) below for help with reqres identifiers.

Reqres structure is extremely standard and never becomes unrecognizable (depending on data loss rates and trustability of the parser), which helps since the data is a compact binary format.

Each reqres starts with a byte identifier:

```
[id]
```

Then you have a split in the parser, as a response *definitely* doesn't need to know about the request URL again.

See [Web request structure](#web-request-structure) for web requests.  
See [Web response structure](#web-response-structure) for web response.

Once you're done reading those, come back here for the rest!

---

And finally, the reqres body. No matter the type or identifier or whether you have a body at all, you **must** include this unsigned big-endian 32-bit integer! It defines the body length/size, which may be 0 for an empty body.

```
[...]
[body-length][...body-bytes]
```

And that's all! You have constructed a perfectly valid reqres (possibly), and it can be correctly parsed by both clients and servers.

---

### Reqres identifier

> See [Terminology](#terminology) above for help with unfamiliar words and/or usages such as reqres.

Defines the byte type of a web request or response (reqres), despite responses not absolutely requiring one.

These identifiers are a single byte representing the index of an enum of sorts, which actually **is** backwards-compatible unlike nearly every other feature.

| Byte | Name     | Description              |
|------|----------|--------------------------|
| 00   | RESPONSE | Flags reqres as response |
| 01   | FETCH    | Fetches data from server |
| 02   | PUT      | Puts data onto server    |
| 03   | REMOVE   | Removes data from server |

---

### Web request structure

> See [Reqres structure](#reqres-structure) if you have not read it yet!

Next, each request defines a path on the server. As mentioned above, all text fields outside the body are encoded as UTF-8 and are length-prefixed!

```
[id]
[path-length][...path-bytes]
```

But most requests need to provide certain metadata that doesn't belong in the body! While none are predefined, it's good to have some in case of special client features or debugging. Metadata specific to **AHTP** sits in its own section of each reqres.

First comes an unsigned big-endian 32-bit integer defining how many key-value pairs of metadata exist. If it's 0, no further metdata will be parsed.

```
[id][path-length][...path-bytes]
[meta-count]
```

Then you need the key-value pairs! This is just spamming UTF-8 length-prefixed text, where the count of these strings must be divisible by two to represent pairs. The first string represents the key, the second string represents the value.

```
[id][path-length][...path-bytes]
[meta-count][pair1-key][pair1-value][pair2-key][pair2-value][...]
```

And that's it for web request structure! Return to [Reqres structure](#reqres-structure) for the rest.

---

### Web response structure

> See [Reqres structure](#reqres-structure) if you have not read it yet!

And that's it for web response structure! Return to [Reqres structure](#reqres-structure) for the rest.
