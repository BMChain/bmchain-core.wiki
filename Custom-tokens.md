# Operations
* custom_token_create_operation
* custom_token_transfer_operation
* custom_token_setup_emissions_operation
* get_custom_tokens

# cli_wallet api
* create_custom_token( control_account, init_supply, broadcast )
* transfer_custom_token( from, to, amount, broadcast )
* setup_emissions( control_account, symbol, schedule_time, inflation_rate, interval_seconds, interval_count, emissions_unit, broadcast )
* get_custom_tokens( limit )

## create_custom_token
* control_account - account which controle new token
* init_supply - string look like "1000.000 TOKEN", where TOKEN is ticker of new custom token, 1000.000 is initial supply of created token.

## transfer_custom_token
* from - sending account
* to - receiving account
* amount - string look like "1.000 TOKEN", with amount of transferred tokens

## get_custom_tokens
Allowы to get list of custom tokens with their properties

## setup_emissions
Allowы to setup emission parameters for new token