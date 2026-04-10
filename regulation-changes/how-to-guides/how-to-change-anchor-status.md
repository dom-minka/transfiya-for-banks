# How to change anchor status

By default, when an anchor is onboarded, it is in `ACTIVE`status. Status can later be modified by using [update flow](how-to-update-anchor-information.md). Changing an Anchor status is an operation performed in case the user's key needs to be suspended, reactivated, or inactivated (cancelled)

### How to suspend an anchor

The following example will suspend the active anchor

```
PUT /api/anchor/wde5rSVBiiGhmS8ixyDsJyv3SuTbVbWjRA
{
    "status": "SUSPENDED_BY_CLIENT"
}
```

When a signer is suspended, it **can** be reactivated. Both `SUSPENDED_BY_CLIENT` and `SUSPENDED_BY_PARTICIPANT` are accepted.

### How to activate an anchor

The following example will activate a suspended anchor

```
PUT /api/anchor/wde5rSVBiiGhmS8ixyDsJyv3SuTbVbWjRA
{
    "status": "ACTIVE"
    "participantReactivation": true | false //true if reactivation was started by participant, otherwise false

}
```

### How to inactivate an anchor

The following example will inactivate the anchor

```
PUT /api/anchor/wde5rSVBiiGhmS8ixyDsJyv3SuTbVbWjRA
{
    "status": "INACTIVE"
}
```

When a signer is in INACTIVE status, it **cannot** be reactivated again



{% hint style="info" %}
To sum up, anchor is created in **ACTIVE** status. Status can switch between **ACTIVE** and **SUSPENDED\_BY\_CLIENT** or **SUSPENDED\_BY\_PARTICIPANT**, and can be inactivated from these by setting status to **INACTIVE**. Once **INACTIVE**, status cannot be changed.
{% endhint %}

| Transfiya Status           | Regulation Name               |
| -------------------------- | ----------------------------- |
| ACTIVE                     | ACTIVA                        |
| SUSPENDED\_BY\_CLIENT      | Bloqueada por el cliente      |
| SUSPENDED\_BY\_PARTICIPANT | Bloqueado por el participante |
| INACTIVE                   | Cancelada                     |



```mermaid
stateDiagram-v2
    state "ACTIVE" as ACTV
    state "SUSPENDED_BY_PARTICIPANT" as SUSPB
    state "SUSPENDED_BY_CLIENT" as SUSP
    state "INACTIVE" as ICTV

    [*] --> ACTV
    
    ACTV --> ICTV
    ACTV --> SUSP
    ACTV --> SUSPB

    ICTV --> [*]

    SUSP --> ACTV: activation<br /> by client
    SUSPB --> ACTV: activation by<br /> participant
    SUSP --> ICTV
    SUSP --> SUSPB

    
    SUSPB --> ACTV

```
