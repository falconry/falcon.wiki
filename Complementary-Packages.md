_If you have found a package particularly helpful in your project, and you don't see it below, please consider editing this page and adding it. Thanks!_

This page provides examples of general-purpose (i.e., not Falcon-specific) Python packages that complement the Falcon web framework. This list is not meant to be exhaustive, or to be interpreted as any kind of endorsement of these packages. Rather, it simply provides a starting point from which to begin your own exploration of potentially useful projects from the Python community. 

* Sessions and caching
  * [beaker](http://beaker.readthedocs.io/en/latest/sessions.html#sessions)
  * [dogpile](https://dogpilecache.readthedocs.io)
  * [PyJWT](https://github.com/jpadilla/pyjwt/)
    * Implements JSON Web Tokens (JWT)
  * [JWCrypto](http://jwcrypto.readthedocs.io) 
    * Implements JSON Web Tokens (JWT) and other Javascript Object Signing and Encryption (JOSE) Web Standards
  * [Biscuits](https://github.com/pyrates/biscuits/)
    * Fast server-side cookie handling 
* Cryptography
  * [cryptography](https://cryptography.io/)
  * [pynacl](https://pynacl.readthedocs.io/)
  * [bcrypt](https://pypi.python.org/pypi/bcrypt/)
  * [pyopenssl](https://pyopenssl.readthedocs.io/)
* Plugin Management
  * [pike](https://pyarmory-pike.readthedocs.io)
* Configuration
  * [toml](https://github.com/uiri/toml)
  * [confuse](http://confuse.readthedocs.io)
  * [loadconfig](https://loadconfig.readthedocs.io)
  * [aumbry](https://aumbry.readthedocs.io/)
* Forms
  * [streaming-form-data](https://github.com/siddhantgoel/streaming-form-data)
    * Use to parse ``multipart/form-data`` in chunks (Editor's Note: As of 3.0+, Falcon supports efficient parsing of [multipart forms](https://falcon.readthedocs.io/en/stable/api/multipart.html) out of the box.)
* Serialization
  * [alchemize](https://alchemize.readthedocs.io/)
  * [ijson](https://github.com/ICRAR/ijson)
    * Iterative JSON parser
  * [jsonschema](https://python-jsonschema.readthedocs.io)
  * [marshmallow](https://marshmallow.readthedocs.io/en/latest/)
  * [msgpack](https://pypi.python.org/pypi/msgpack-python/)
  * [msgspec](https://jcristharif.com/msgspec/)
    * One of the fastest data serialization and validation libraries; supports JSON, Msgpack and YAML; see also: [Msgspec Integration](https://falcon.readthedocs.io/en/stable/user/recipes/msgspec-integration.html)
  * [orjson](https://github.com/ijl/orjson)
    * A fast JSON library wrapping Rust's Serde
  * [python-rapidjson](https://github.com/python-rapidjson/python-rapidjson)
  * [ujson](https://pypi.python.org/pypi/ujson)
    * Warning: Only use with CPython (ujson is actually slower than json on PyPy)
* Request validation
  * [webargs](https://webargs.readthedocs.io/en/latest/)
* Databases
  * [SQLAlchemy](http://www.sqlalchemy.org/)
  * [SQLAlchemy-Utils](https://sqlalchemy-utils.readthedocs.io/)
  * [psycopg2cffi](https://pypi.python.org/pypi/psycopg2cffi)
  * [Pony ORM](https://ponyorm.org)
* Files
  * [aiofiles](https://github.com/Tinche/aiofiles)
    * For use with Falcon's ASGI apps
* Rate Limiting
  * [backoff](https://pypi.python.org/pypi/backoff)
  * [limits](https://pypi.python.org/pypi/limits/1.2.0)
* Testing
  * [pytest](http://doc.pytest.org/)
  * [specter](https://specter.readthedocs.io)
  * [pretend](https://pypi.python.org/pypi/pretend)
  * [testing.postgresql](https://pypi.python.org/pypi/testing.postgresql/)
  * [pifpaf](https://github.com/jd/pifpaf)
    * Similar to `testing.postgresql`, but supports many popular databases

:point_right: In addition to the above Python packages, you may want to check out OAuth, rate-limiting, and other features offered by popular open-source API gateways:
* [Apache APISIX](https://api7.ai/apisix)
* [Express Gateway](https://www.express-gateway.io/)
* [Kong API Gateway](https://docs.konghq.com/)
* [KrakenD Community Edition](https://github.com/krakend/krakend-ce)
* [Tyk API Gateway](https://github.com/TykTechnologies/tyk)
