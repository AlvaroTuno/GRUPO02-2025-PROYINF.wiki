# API Transbank
* https://webpay3gint.transbank.cl/rswebpaytransaction/api/webpay/v1.2/transactions (transaccion)
  * Metodo POST para crear la transaccion.
  * Recibe los siguientes parametros: buy_order, session_id, amount, return_url.
  * Devuelve un token y la url del formulario de pago.
  * Ejemplo:
const transaction = WebpayPlus.Transaction.buildForIntegration(
  "commerceCode",
  "APIKey"
);
const response = await transaction.create(
  buyOrder,
  sessionId,
  amount,
  returnUrl
);

**Devuelve**
response.url
response.token
* https://webpay3gint.transbank.cl/rswebpaytransaction/api/webpay/v1.2/transactions/%7Btoken%7D (confirmar transaccion) 
  * Metodo PUT para confirmar y obtener el resultado cuando webpay autorice.
  * Recibe como parametro el token generado anteriormente.
  * Devuelve: vci, amount, status, buy_order, session_id, card_detail, card_detail.card_number, accounting_date, transaction_date, authorization_code, payment_type_code, response_code, installments_amount, installments_number, balance.
  * Ejemplo:
const transaction = WebpayPlus.Transaction.buildForIntegration(
  "commerceCode",
  "APIKey"
);
const response = await transaction.commit(token);

**Devuelve**
response.vci
response.amount
response.status
response.buy_order
response.session_id
response.card_detail
response.accounting_date
response.transaction_date
response.authorization_code
response.payment_type_code
response.response_code
response.installments_amount
response.installments_number
response.balance

# API Clave Única

* https://accounts.claveunica.gob.cl/openid/authorize (login) 
  * Metodo GET que envia una solicitud de autenticacion al servicio de clave unica.
  * Recibe los siguientes parametros: client_id, response_type, scope, redirect_uri, state.
  * Devuelve una redireccion a la pagina que presento el llamado agregando a la url code y state.
  * Ejemplo: 
https://accounts.claveunica.gob.cl/openid/authorize/?client_id=Wbgx7HkjoeU6uarez3uYnn41V
mGkd600&response_type=code&scope=openid run
name&redirect_uri=https%3A%2F%2Fintegrador.cl%2Fcallback&state=abcdefgh

**Devuelve**
https://sitio.ejemplo.gob.cl/callback?code=aa4af81bc6574800be&state=e3aada0fed99c4
* https://accounts.claveunica.gob.cl/openid/token (token)
  * Metodo POST que cambia el código de autorización por el token de acceso.
  * Recibe los siguientes parametros: client_id, client_secret, redirect_uri, grant_type, code, state.
  * Devuelve un JSON que contiene el token retornado
  * Ejemplo:
https://accounts.claveunica.gob.cl/openid/token/-H "content-type:
application/x-www-form-urlencoded; charset=UTF-8"--data
"client_id=123&client_secret=456&redirect_uri=https%3A%2F%2Fexample.com&grant_type=autho
rization_code&code=aa4af81bc6574800bee3aada0fed99c4&state=abcdefgh"

**Devuelve**
{
"access_token": "95104ab471534af08683aefa7d0935a3",
"token_type": "bearer",
"expires_in": 3600,
"id_token": “eyJhbGciOiJSUzI1NiIsIm6Ijg1ZGVjMDU1MjZmNjUwZlMTI4NTc3NGM3In0"
}


* https://accounts.claveunica.gob.cl/openid/userinfo (datos usuario)
  * Metodo POST para obtener información de ciudadano por medio del Token de
autorización.
  * Recibe los siguientes parametros: un Header que contiene: authorization:Bearer, token.
  * Devuelve un JSON con los datos del ciudadano.
  * Ejemplo:
 https://accounts.claveunica.gob.cl/openid/userinfo/-X POST -H "authorization: Bearer
2718e590ec7e47858e4af5922050d28b"

**Devuelve**
{
  "sub": "1234567",
  "RolUnico": {
    "DV": "9",
    "numero": 12345678,
    "tipo": "RUN"
  },
  "name": {
    "apellidos": [
      "Del Río",
      "Gonzalez"
    ],
    "nombres": [
      "María",
      "Carmen"
    ]
  }
}

