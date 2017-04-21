```
__tcoap_error tcoap_tx_data(__tcoap_handle * const handle, const uint8_t *buf, const uint32_t len)
{
    (void)handle;

    /* send data via modem */
    modem_send_data(buf, len);

    return TCOAP_OK;
}


/* implementation for rtos */
__tcoap_error tcoap_wait_event(__tcoap_handle * const handle, const uint32_t timeout_ms)
{
    uint32_t err;

    err = rtos_wait_event(TCOAP_DATA_DID_RECEIVE_EVENTGR, timeout);

    if (err == RTOS_OK) {
        return TCOAP_OK;
    } else if (err = RTOS_TIMEOUT) {
        return TCOAP_TIMEOUT_ERROR;
    }
}
```