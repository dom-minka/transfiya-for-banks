# API reference

### Onboard anchor

{% openapi-operation spec="minka-api" path="/api/anchors/onboard" method="post" %}
[OpenAPI minka-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8101c32354d84d6f0216bf1a67d5b74549727c2cd2c5838b1480f9ffca060c42.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260410%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260410T133112Z&X-Amz-Expires=172800&X-Amz-Signature=9eaad1a70008912b6095548cc071fe62e8430894be8e037f227050e03a56815a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

### Lookup account

{% openapi-operation spec="minka-api" path="/api/accounts/lookup" method="post" %}
[OpenAPI minka-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8101c32354d84d6f0216bf1a67d5b74549727c2cd2c5838b1480f9ffca060c42.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260410%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260410T133112Z&X-Amz-Expires=172800&X-Amz-Signature=9eaad1a70008912b6095548cc071fe62e8430894be8e037f227050e03a56815a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

### Lookup anchor

{% openapi-operation spec="minka-api" path="/api/anchors/lookup/{aliasValue}" method="post" %}
[OpenAPI minka-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8101c32354d84d6f0216bf1a67d5b74549727c2cd2c5838b1480f9ffca060c42.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260410%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260410T133112Z&X-Amz-Expires=172800&X-Amz-Signature=9eaad1a70008912b6095548cc071fe62e8430894be8e037f227050e03a56815a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

### Update anchor

{% openapi-operation spec="minka-api" path="/api/anchors/{signerHandle}" method="put" %}
[OpenAPI minka-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8101c32354d84d6f0216bf1a67d5b74549727c2cd2c5838b1480f9ffca060c42.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260410%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260410T133112Z&X-Amz-Expires=172800&X-Amz-Signature=9eaad1a70008912b6095548cc071fe62e8430894be8e037f227050e03a56815a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

### Endpoints accepting signer handle

Following is the list of endpoints that have no logical changes, however they accept signer reference instead of wallet reference for newly onboarded anchors (which will not have wallets attached):



**Query historic transfers**

{% openapi-operation spec="minka-api" path="/api/accounts/{walletOrSignerHandle}/historic-transfers" method="get" %}
[OpenAPI minka-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8101c32354d84d6f0216bf1a67d5b74549727c2cd2c5838b1480f9ffca060c42.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260410%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260410T133112Z&X-Amz-Expires=172800&X-Amz-Signature=9eaad1a70008912b6095548cc071fe62e8430894be8e037f227050e03a56815a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

**Query transfers:**

{% openapi-operation spec="minka-api" path="/api/accounts/{walletOrSignerHandle}/transfers" method="get" %}
[OpenAPI minka-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8101c32354d84d6f0216bf1a67d5b74549727c2cd2c5838b1480f9ffca060c42.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260410%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260410T133112Z&X-Amz-Expires=172800&X-Amz-Signature=9eaad1a70008912b6095548cc071fe62e8430894be8e037f227050e03a56815a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

**Reject transfer:**

{% openapi-operation spec="minka-api" path="/api/accounts/{walletOrSignerHandle}/transfers/{transferId}/reject" method="post" %}
[OpenAPI minka-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8101c32354d84d6f0216bf1a67d5b74549727c2cd2c5838b1480f9ffca060c42.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260410%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260410T133112Z&X-Amz-Expires=172800&X-Amz-Signature=9eaad1a70008912b6095548cc071fe62e8430894be8e037f227050e03a56815a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

**Accept transfer:**

{% openapi-operation spec="minka-api" path="/api/accounts/{walletOrSignerHandle}/transfers/{transferId}/accept" method="post" %}
[OpenAPI minka-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8101c32354d84d6f0216bf1a67d5b74549727c2cd2c5838b1480f9ffca060c42.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260410%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260410T133112Z&X-Amz-Expires=172800&X-Amz-Signature=9eaad1a70008912b6095548cc071fe62e8430894be8e037f227050e03a56815a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

### Sending timestamps

{% openapi-operation spec="minka-api" path="/api/anchors/lookup/{requestId}/timestamps" method="post" %}
[OpenAPI minka-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8101c32354d84d6f0216bf1a67d5b74549727c2cd2c5838b1480f9ffca060c42.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260410%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260410T133112Z&X-Amz-Expires=172800&X-Amz-Signature=9eaad1a70008912b6095548cc071fe62e8430894be8e037f227050e03a56815a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

{% openapi-operation spec="minka-api" path="/transfiya/v2/transfers/{transferId}/timestamps" method="post" %}
[OpenAPI minka-api](https://4401d86825a13bf607936cc3a9f3897a.r2.cloudflarestorage.com/gitbook-x-prod-openapi/raw/8101c32354d84d6f0216bf1a67d5b74549727c2cd2c5838b1480f9ffca060c42.json?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=dce48141f43c0191a2ad043a6888781c%2F20260410%2Fauto%2Fs3%2Faws4_request&X-Amz-Date=20260410T133112Z&X-Amz-Expires=172800&X-Amz-Signature=9eaad1a70008912b6095548cc071fe62e8430894be8e037f227050e03a56815a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
{% endopenapi-operation %}

