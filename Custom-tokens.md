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
* control_account - account which control new token
* init_supply - string look like "1000.000 MY_BEST_TOKEN", where MY_BEST_TOKEN is ticker of new custom token, 1000.000 is initial supply of created token.

## transfer_custom_token
* from - sending account
* to - receiving account
* amount - string look like "1.000 MY_BEST_TOKEN", with amount of transferred tokens

## get_custom_tokens
Allows to get list of custom tokens with their properties

## setup_emissions
Allows to setup emission parameters for new token
* schedule_time - start time for emission new tokens, string like "2018-12-30T23:59:59"
* inflation_rate - inflation rate, defines how many new tokens will be produce each emission interval
* interval_seconds
* interval_count - this parameter and interval_seconds are used for calculate new emission time by using formula new_schedule_time = schedule_time + (interval_seconds * interval_count)