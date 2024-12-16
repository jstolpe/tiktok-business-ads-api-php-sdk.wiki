To create a campaign with the TikTok API you need to have and advertiser id and an access token.

[YouTube Tutorial](https://www.youtube.com/watch?v=Dyz8j_gSwlA&list=PL0glhsZ01I-BWnpaKgiz07Gh-l0D32qLG&index=2)

## Create Campaign
Create a campaign with the TikTok API PHP SDK.
```php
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
## Get Campaign
Get info for a list of campaign ids.
```php
use TikTokAds\Campaign\Campaign;
use TikTokAds\Campaign\CampaignFields;

$campaign = new Campaign( array( // instantiate with params
    'environment' => '<ENVIRONMENT>',
    'access_token' => '<ACCESS_TOKEN>'
) );

$campaigns = $campaign->getSelf( array( // get campaign vars
    CampaignFields::ADVERTISER_ID => '<ADVERTISER_ID>',
    CampaignFields::PAGE_SIZE => <PAGE_SIZE>,
    CampaignFields::PAGE => <PAGE>,
    CampaignFields::FILTERING => array( // filter array
        CampaignFields::CAMPAIGN_IDS => array(
            '<CAMPAIGN_ID>',
	    '<CAMPAIGN_ID>'
        )
    )
) );

if ( $campaign->nextPageRequest ) {
    // get next page
    $nextPage = $campaign->getPageNext();
}

if ( $campaign->prevPageRequest ) {
    // get prev page
    $nextPage = $campaign->getPagePrev();
}
```
## Update Campaign
Update campaign.
```php
use TikTokAds\Campaign\Campaign;
use TikTokAds\Campaign\CampaignFields;

$campaign = new Campaign( array( // instantiate with params
    'environment' => '<ENVIRONMENT>',
    'access_token' => '<ACCESS_TOKEN>'
) );

$campaign->update( array( // get campaign vars
    CampaignFields::ADVERTISER_ID => '<ADVERTISER_ID>',
    CampaignFields::CAMPAIGN_ID => $campaignId,
    CampaignFields::CAMPAIGN_NAME => '<CAMPAIGN_NAME>'
) );
```
## Get Campaign Quota Info
Use this endpoint to get the quota for Dedicated Campaigns per ad network, the ad group quota under a campaign, and the ad quota for an ad group within a SKAN 4.0 Dedicated Campaign.
```php
use TikTokAds\Campaign\Campaign;
use TikTokAds\Campaign\CampaignFields;

$campaign = new Campaign( array( // instantiate with params
    'environment' => '<ENVIRONMENT>',
    'access_token' => '<ACCESS_TOKEN>'
) );

$campaign->getQuotaInfo( array( // campaign params
    CampaignFields::ADVERTISER_ID => '<ADVERTISER_ID>',
    CampaignFields::APP_ID => '<APP_ID>',
    CampaignFields::CAMPAIGN_ID => '<CAMPAIGN_ID>'
) );
```
## Update Campaign Operation Status
Use this endpoint to enable, disable or delete a campaign. 
```php
use TikTokAds\Campaign\Campaign;
use TikTokAds\Campaign\CampaignFields;

$campaign = new Campaign( array( // instantiate with params
    'environment' => '<ENVIRONMENT>',
    'access_token' => '<ACCESS_TOKEN>'
) );

$campaign->statusUpdate( array( // campaign params
    CampaignFields::ADVERTISER_ID => '<ADVERTISER_ID>',
    CampaignFields::CAMPAIGN_IDS => array(
        '<CAMPAIGN_ID>',
        '<CAMPAIGN_ID>'
    ),
    CampaignFields::OPERATION_STATUS => '<OPERATION_STATUS>'
) );
```