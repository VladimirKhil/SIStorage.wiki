You could implement SIStorage API in your service.

Required methods:

* `GET /api/v1/info`: describe whether you storage supports random package generation (usually not);
* `GET /api/v1/facets/*`: return required facets to support rich packages search UI. Start with providing languages info; then the client will query other facets for its preferred language
* `GET /api/v1/packages`: search packages with pagination support
* `GET /api/v1/packages/{packageId}`: get direct package information

Optional methods:

* `GET /api/v1/packages/{packageId}/download` (or any other link): set package.contentUri field to this value and use this link to increment package download counter and redirect client to direct download link after that
* `POST /api/v1/packages/random`: generate random package (if random generation is supported in _info_ response)

[swagger.json](https://github.com/VladimirKhil/SIStorage/files/15002434/swagger.json)

