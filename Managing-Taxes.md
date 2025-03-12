Zen Cart can be configured to handle taxes for online purchases. You should consult your local tax authority for tax advice as it relates to your business.
A report of all taxes paid for a time period can be quickly retrieved using the report provided by the [Monthly Sales and Tax](https://www.zen-cart.com/downloads.php?do=file&id=734) plugin.

## Configure the Store Location (Zone)
If the wrong country or zone has been selected for the store, problems will ensue with the handling of taxes. After you have logged into the Zen Cart
admin interface you can check and change these configuration settings. The settings for "Country" and "Zone" are found in `Configuration :: My Store`:

![image](https://github.com/user-attachments/assets/37999937-a27e-4152-ae23-2c9de66468ef)
![image](https://github.com/user-attachments/assets/924bc9fd-c8bf-4717-94a7-9bca826979c0)

## Configure Base Taxes for a State
Tax rates can be defined for any number of zones. Each Zone can contain any number of geographical locations. Tax Zones are configured by
navigating to `Locations / Taxes :: Zones Definitions` in the Zen Cart admin interface:

![image](https://github.com/user-attachments/assets/79efa0f8-7fe4-4b19-92da-3f009dc4ea2e)

### Add a State (Zone Definition)
 Click the "Insert" button from the Zone Definitions listing above to add a new state/zone:

![image](https://github.com/user-attachments/assets/7a40dca4-6bb2-4f55-acd1-415bae7276e7)

### Add a Location to the State
From the State/Zone definition added above, click the associated "Details" button. You'll initially see a listing of locations for the selected state/zone.  Click the "Insert" button at the bottom of the listing to view the location-entry form.  Choose the "Country" and "Zone" (state) and click the "Insert" button from that form.

![image](https://github.com/user-attachments/assets/351104fb-1a0e-4958-a32a-b7ce3c463c81)

### Add the Base Tax for the State
Navigate to `Locations / Taxes :: Tax Rates`  in the Zen Cart admin interface and press the "Insert" button at the bottom of the listing. Supply the state's base tax rate and a description, then click the "Insert" button from that form.

![image](https://github.com/user-attachments/assets/cb12fc28-a09a-47e6-a527-54568a15525c)

## Configure Local Sales Taxes
Local sales tax can be configured in many different ways. In most US locations these are done by county and city. Local sales tax will be added to the
state sales tax on the order. Customers (and the store) will be able to see the sales tax charged for their order.

Navigate to `Locations / Taxes :: Local Sales Taxes` in the Zen Cart admin.  Shown below are a couple of examples:

![image](https://github.com/user-attachments/assets/f36246b7-bfc2-46b6-a5b8-b9abdb527488)


