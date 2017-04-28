```

/*
 * @brief Example for block-wise.
 *        Get a configuration from server and write it to the flash memory.
 *
 * @Author:  Serge Maslyakov
 * @Created: 27 Apr 2017
 *
 */


#include "srv_get_config_task.h"

#include "includes.h"

#include "server_utils.h"
#include <tcoap_helpers.h>

#include "coap/coap_transport.h"
#include "configuration/configuration.h"



static struct {
    uint16_t block_num;
    uint16_t next_block_num;
} config_manager;


static void get_config_response_callback(const struct tcoap_request_descriptor * const reqd, const tcoap_result_data * const result);
static bool write_config(const tcoap_data * const data, const uint32_t shift);



/**
 *
 */
tcoap_error srv_get_config_task(tcoap_request_descriptor * const request, const uint32_t token)
{
    tcoap_error err;

    tcoap_blockwise_data bw;
    uint8_t value;

    tcoap_option_data opt_etag;
    tcoap_option_data opt_path;
    tcoap_option_data opt_block2;

    /* initialize */
    config_manager.block_num = 0;
    config_manager.next_block_num = 0;

    srv_fill_etag_opt(&opt_etag, &token);
    srv_fill_uri_path_opt(&opt_path, "config");

    bw.fld.block_szx = 2;  /* 64 bytes */
    bw.fld.more = 0;

    opt_etag.next = &opt_path;
    opt_path.next = &opt_block2;

    do {
        /* block wise */
        bw.fld.num = config_manager.next_block_num;
        tcoap_fill_block2_opt(&opt_block2, &bw, &value);

        request->payload.len = 0;
        request->code = TCOAP_REQ_GET;
        request->tkl = 2;
        request->type = tc_handle.transport == TCOAP_UDP ? TCOAP_MESSAGE_CON : TCOAP_MESSAGE_NON;
        request->options = &opt_etag;
        request->response_callback = get_config_response_callback;

        tcoap_debug(&tc_handle, true);
        err = tcoap_send_coap_request(&tc_handle, request);

    } while (config_manager.block_num != config_manager.next_block_num && err == TCOAP_OK);

    return err;
}


/**
 *
 */
static void get_config_response_callback(const struct tcoap_request_descriptor * const reqd, const tcoap_result_data * const result)
{
    (void)reqd;

    const tcoap_option_data * block2;
    tcoap_blockwise_data bw;

    if (TCOAP_EXTRACT_CLASS(result->resp_code) == TCOAP_SUCCESS_CLASS && result->payload.len > 0)
    {
        /* get block2 option */
        block2 = tcoap_find_option_by_number(result->options, TCOAP_BLOCK2_OPT);

        if (block2 != NULL) {
            tcoap_extract_block2_from_opt(block2, &bw);

            /* shift counters */
            config_manager.block_num = bw.fld.num;

            if (bw.fld.more) {
                config_manager.next_block_num = bw.fld.num + 1;
            }

            /* write data */
            write_config(&result->payload, config_manager.block_num * tcoap_decode_szx_to_size(bw.fld.block_szx));
        } else {
            /* finish transfer */
            config_manager.block_num = config_manager.next_block_num = 0;
        }
    }
}


static bool write_config(const tcoap_data * const data, const uint32_t shift)
{
    return cfg_write_raw_config(data->buf, data->len, shift);
}


```