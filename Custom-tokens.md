## Operations
* custom_token_create_operation
* custom_token_transfer_operation
* custom_token_setup_emissions_operation
* get_custom_tokens

## cli_wallet api
* create_custom_token( control_account, init_supply, broadcast )
Allow to create custom token


* transfer_custom_token( from, to, amount, broadcast )
* setup_emissions( control_account, symbol, schedule_time, inflation_rate, interval_seconds, interval_count, emissions_unit, broadcast )
* get_custom_tokens( limit )