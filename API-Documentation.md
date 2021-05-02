# Server
Server is currently at the domain: [https://trie.er1c.me/](https://trie.er1c.me/) using a DigitalOcean droplet.
**Please note:** The server will only allow secure connections (HTTPS), so ensure that you specify HTTPS when accessing the API.

# API Endpoints
## GET /words/
Returns JSON object of entire trie data structure, without formatting. 

### cURL
`curl https://trie.er1c.me/words/`

### CLI usage
`trie-cli words get --pp`<br>
--pp: add this flag to pretty print the JSON in the console as pure characters.

### Example response
```javascript
{"root": {"children": {"h": {"children": {"i":{"children": {}, "isWord": true}, "isWord": false}, "isWord": false}}}}
```

## POST /words/{word}
Adds word to the trie. Sends a 400 Bad Request if the word is already in the trie. Special characters except spaces will be stripped from the word and all letters will be made lowercase. 

### cURL 
`curl -X POST https://trie.er1c.me/words/{word}`

### CLI usage
`trie-cli words add`

## DELETE /words/{word}
Deletes a word from the trie. Sends a 400 Bad Request if the word is already in the trie. 

### cURL
`curl -X DELETE https://trie.er1c.me/words/{word}`

### CLI usage
`trie-cli words delete`

## GET /find/{word}
Finds whether or not a word is in the trie.

### cURL
`curl https://trie.er1c.me/find/{word}`

### CLI usage
`trie-cli find`

### Example response
```javascript
{"success:: true, "found": true}
```

## GET /autocomplete/{prefix}/{maxResults}
Returns up to maxResults amount of autocomplete suggestions for the specified prefix in an array.

### cURL
`curl https://trie.er1c.me/autocomplete/{prefix}/{maxResults}`

### CLI usage
`trie-cli auto --max=5`
--max: flag governs the maximum amount of suggestions that can be returned; default is set to 5

### Example response
```javascript
{"success":true,"words":["tram","true","triumph"]}
```