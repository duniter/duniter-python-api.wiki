To send a certification, you need to get informations about the last block.

You also need to create two documents:

* A SeffCertification document of the certified pubkey
* A Certification document containing informations from the SelfCertification

You will need the credentials (salt and password) of the certifier. Those credentials should be kept secret.
So you will have to prompt them in the console or gui of your application.
Here we just put them in a credentials.txt file.

```python
import asyncio
import aiohttp
from aiohttp.client_reqrep import ClientResponse
import duniterpy.api.bma as bma
from duniterpy.documents import BMAEndpoint, BlockUID, SelfCertification, Certification
from duniterpy.key import SigningKey


# CONFIG #######################################

# You can either use a complete defined endpoint : [NAME_OF_THE_API] [DOMAIN] [IPv4] [IPv6] [PORT]
# or the simple definition : [NAME_OF_THE_API] [DOMAIN] [PORT]
# Here we use the BASIC_MERKLED_API
BMA_ENDPOINT = "BASIC_MERKLED_API cgeek.fr 9330"

# Public key of the certifier
FROM_PUBKEY = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"

# Credentials should be prompted kept in a separate secure file.
# Create a file with the salt on the first line and the password on the second line,
# the script will load them from the file
FROM_CREDENTIALS_FILE = "/path/to/credentials.txt"

# Public key to certified
TO_PUBKEY = "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"

################################################


# Latest duniter-python-api is asynchronous and you have to create an aiohttp session to send request
# ( http://pythonhosted.org/aiohttp )
AIOHTTP_SESSION = aiohttp.ClientSession()

async def get_current_block():
    """
    Get the current block data

    :rtype: dict
    """
    # Here we request for the path blockchain/block/N
    return await bma.blockchain.Current(BMAEndpoint.from_inline(BMA_ENDPOINT).conn_handler()) \
        .get(AIOHTTP_SESSION)

async def get_self_certification(current_block, pubkey):
    """
    Get the SelfCertification document of the pubkey

    :param dict current_block: Current block data
    :param str pubkey: Public key

    :rtype: SelfCertification
    """
    # Here we request for the path wot/lookup/pubkey
    lookup_data = await bma.wot.Lookup(BMAEndpoint.from_inline(BMA_ENDPOINT).conn_handler(), pubkey)\
        .get(AIOHTTP_SESSION)

    # init vars
    uid = None
    timestamp = BlockUID.empty()
    signature = None

    # parse results
    for result in lookup_data['results']:
        if result["pubkey"] == pubkey:
            uids = result['uids']
            for uid_data in uids:
                # capture data
                timestamp = BlockUID.from_str(uid_data["meta"]["timestamp"])
                uid = uid_data["uid"]
                signature = uid_data["self"]

            # return self-certification document
            return SelfCertification(
                version=2,
                currency=current_block['currency'],
                pubkey=pubkey,
                uid=uid,
                ts=timestamp,
                signature=signature
            )

async def certify(current_block, self_cert_document, from_pubkey, salt, password):
    """
    Certify a pubkey

    :param dict current_block: Current block data
    :param SelfCertification self_cert_document: SelfCertification document
    :param str from_pubkey: Pubkey of the certifier
    :param str salt: Secret salt (DO NOT SHOW IT ANYWHERE, IT IS SECRET !!!)
    :param str password: Secret password (DO NOT SHOW IT ANYWHERE, IT IS SECRET !!!)

    :rtype: ClientResponse
    """
    # construct Certification Document
    certification = Certification(
        version=2,
        currency=current_block['currency'],
        pubkey_from=from_pubkey,
        pubkey_to=self_cert_document.pubkey,
        timestamp=BlockUID(current_block['number'], current_block['hash']),
        signature=""
    )
    # sign document
    key = SigningKey(salt, password)
    certification.sign(self_cert_document, [key])

    # set post data with signed document
    data = {'cert': certification.signed_raw(self_cert_document)}

    # Here we request for the path wot/certify
    return await bma.wot.Certify(BMAEndpoint.from_inline(BMA_ENDPOINT).conn_handler()) \
        .post(AIOHTTP_SESSION, **data)

async def main():
    """
    Main code
    """
    # capture current block to get version and currency and blockstamp
    current_block = await get_current_block()

    # create our SelfCertification document to sign the Certification document
    self_cert_document = await get_self_certification(current_block, TO_PUBKEY)

    # load credentials from a text file
    credentials = open(FROM_CREDENTIALS_FILE).readlines()

    # send the Certification document to the node
    response = await certify(current_block, self_cert_document, FROM_PUBKEY, credentials[0], credentials[1])

    print(response)

    response.close()

with AIOHTTP_SESSION:

    # Latest duniter-python-api is asynchronous and you have to use asyncio, an asyncio loop and a "as" on the data.
    # ( https://docs.python.org/3/library/asyncio.html )
    asyncio.get_event_loop().run_until_complete(main())


```