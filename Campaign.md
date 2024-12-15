To create a campaign with the TikTok API you need to have and advertiser id and an access token.

## Create Campaign
Create a campaign with the TikTok API PHP SDK.
```php
/**
* CAMPAIGN
*/
use TikTokAds\Campaign\Campaign;
use TikTokAds\Campaign\CampaignFields;

$campaign = new Campaign( array( // instantiate with params
    'environment' => '<ENVIRONMENT>',
    'access_token' => '<ACCESS_TOKEN>'
) );

$newCampaign = $campaign->create( array( // create campaign vars
    CampaignFields::ADVERTISER_ID => '<ADVERTISER_ID>',
    CampaignFields::OBJECTIVE_TYPE => '<OBJECTIVE_TYPE>',
    CampaignFields::CAMPAIGN_NAME => '<CAMPAIGN_NAME>',
    CampaignFields::BUDGET_OPTIMIZE_ON => true,
    CampaignFields::OPTIMIZATION_GOAL => '<OPTIMIZATION_GOAL>',
    CampaignFields::BID_TYPE => '<BID_TYPE>',
    CampaignFields::BUDGET_MODE => '<BUDGET_MODE>',
    CampaignFields::BUDGET => '<BUDGET>'
) );
	
if ( $newCampaign->hasErrors() ) { // errors in creation
    echo 'Error: ' . $newCampaign->message;
} else { // no errors
    echo  'Campaign ID: ' . $newCampaign->data->campaign_id;
}
```