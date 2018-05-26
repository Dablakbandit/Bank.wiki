    # SaveType: Either File or MySQL
    SaveType: File
    
    # The command used in the plugin
    Command: bank
    
    # Disabled Worlds
    Disabled_Worlds:
    - Example1
    - Example2
    
    # Slot options
    Slots:
      # The default amount of slots given to players
      Default_Slots: 50
      # Maximum amount of slots players are able to buy
      Max_Buy_Slots: 300
      # Allow buying of slots
      Sell: true
      # Cost per slot
      Slot_Cost: 1.0
      # Combine permission slots rather than take the highest
      Combine_Permission: false
      # Slots are per tab rather than global
      Per_Tab: false
      # Buy slots per tab otherwise slots are added to each tab
      Buy_Per_Tab: true
    
      # Converters
    Converters:
      # Bankcraft from bukkit.org
      Bankcraft:
        # Whether the converter is enabled or not
        Enabled: false
      # ChestBank from bukkit.org
      ChestBank:
        # Whether the converter is enabled or not
        Enabled: false
      # EconomyBank from bukkit.org
      EconomyBank:
        # Whether the converter is enabled or not
        Enabled: false
    
    # Money options
    Money:
      # Whether money is enabled or not
      Enabled: true
      # Maximum amount of money, by default it is the maximum double in java
      Max: 1.7976931348623157E308
      # Enable interest, doesn't work with MySQL
      Interest_Enabled: false
      # % Gained whilst online 1.0 is 100%
      Percent_Gained_Online: 0.01
      # % Gained whilst offline 1.0 is 100%
      Percent_Gained_Offline: 0.001
      # The interval in seconds to give interest
      Interest_Timer: 1800
      # This is set when the plugin is disabled so it remembers when to next give interest
      Interest_Next: 0
      # Enable Messages for when giving interest
      Interest_Message_Enabled: false
      # Maximum amount of interest able to be given, default maximum double
      Interest_Max: 1.7976931348623157E308
      # Not used currently
      Cheque_Enabled: true
      # Money is only able to be full dollars eg no cents
      Full_Dollars: false
      # Only able to deposit full dollars (fixes problem with essentials vault)
      Deposit_Full: false
      # Default amount of money a player gets on their first join
      Default: 0.0
      # Maximum amount of offline interest able to be given, default maximum double
      Interest_Max_Offline: 1.7976931348623157E308
      # Minimum amount in the bank to give interest
      Interest_Account_Minimum: 0.0
      # Enable sending money to other players
      Send_Other: true
    
    # Exp options
    Exp:
      # Whether exp is enabled or not
      Enabled: true
      # Maximum amount of Exp, by default it is the maximum int in java
      Max: 2.147483647E9
      # Enable interest, doesn't work with MySQL
      Interest_Enabled: false
      # % Gained whilst online 1.0 is 100%
      Percent_Gained_Online: 0.01
      # % Gained whilst offline 1.0 is 100%
      Percent_Gained_Offline: 0.001
      # The interval in seconds to give interest
      Interest_Timer: 1800
      # This is set when the plugin is disabled so it remembers when to next give interest
      Interest_Next: 0
      # Enable Messages for when giving interest
      Interest_Message_Enabled: false
      # Maximum amount of interest able to be given, default maximum integer
      Interest_Max: 2.147483647E9
      # Default amount of exp a player gets on their first join
      Default: 0.0
      # Maximum amount of offline interest able to be given, default maximum int
      Interest_Max_Offline: 2.147483647E9
      # Minimum amount in the bank to give interest
      Interest_Account_Minimum: 0.0
      # Enabled sending exp to other players
      Send_Other: true
    
    # Pin options
    Pin:
      # Whether pin is enabled or not
      Enabled: true
      # Whether to always ask for the pin when opening
      Always: false
    
    # Expire options
    Expire:
      # Whether Expire is enabled or not
      Enabled: true
      # The amount of days a bank can be inactive for before deletion
      Days: 30
    
    #Death options
    Death:
      #Remove items on death
      Lose_Items: false
      #Remove money on death
      Lose_Money: false
      #Remove exp on death
      Lose_Exp: false
    
    # Enable debug messages in the plugin
    Debug: false
    
    # Item options
    Items:
      # Whether items are enabled or not
      Enabled: true
      # Makes the default opening go to the item interface
      Only: false
    
    # Tab options
    Tabs:
      # Whether tabs are enabled or not
      Enabled: true
      # When enabled players require permission bank.tabs.<i> to put items into the tab
      Permission: false
      # Default amount of tabs available
      Default: 9
      # Allow buying of tabs
      Sell: false
      # Cost per tab
      Tab_Cost: 1.0
      
    
    # Timings (not too important)
    Timings: false
    
    # When enabled it will switch to the other save type if valid (requires valid mysql.yml)
    Convert: false
    
    # Save options(will save when one of the following happens)
    Save:
      Money_Deposit: false
      Money_Withdraw: false
      Exp_Deposit: false
      Exp_Withdraw: false
      Item_Deposit: false
      Item_Withdraw: false
    
    # Loan options
    Loans:
      # Enable loans
      Enabled: false
      # Multiple loans
      Multiple:
        # Enable multiple loans
        Enabled: false
        # Maximum loans
        Max: 5
      # Cost to take out a loan
      Cost: 0.0
      # Cost percentage to take out a loan (0.1 is 10%)
      Cost_Percent: 0.0
      # Loan amounts
      Amount:
        # Default maximum amount
        Default: 100.0
        # Combine permissions for max loan
        Combine_Permission: false
      # Loan interest
      Interest:
        # Enable loan interest
        Enabled: false
        # Rate of interest (0.02 is 2%)
        Rate: 0.02
        # Timer in seconds of the rate (1800 is 30mins)
        Timer: 1800
        # Next time to trigger (will count down to 0 then go to Timer)
        Next: 0
        # Interest message
        Message:
          # Enable interest message
          Enabled: false
      # Loan payback
      Payback:
        # Enable loan payback
        Enabled: true
        # Sync to interest or not
        Sync_Interest: false
        # Timer in seconds of the payback (1800 is 30mins)
        Timer: 1800
        # Next time to trigger (will count down to 0 then go to Timer)
        Next: 0
        # Minimum amount of payback
        Minimum: 0
        # Rate of payback (0.03 is 3%, around 33 times of payback till payed off)
        Rate: 0.03
		# Enable custom payback from users
		Custom: false
        # Loans payback failed 
        Failed:
          # Enable loans payback failed
          Enabled: true
          # Commands to run (if it failed 2 times will run 1 aswell)
          Commands:
            '1':
            - jail <name> 10m Failed to pay loan
            '3':
            - jail <name> 15m Failed to pay loan
	   # Loan deadline
	  Deadline:
	    # Enable loan deadline
		Enabled: true
		# Deadline in real days
		Days: 1
		# Check every x minutes
		Check: 5
		# Commands to run if they go past the deadline
		Commands:
		- bank admin loans remove <loan_id>
		- bank admin loans clear <uuid>
		- tempban <uuid> 10m Failed to pay loans
		
    
    # Logs options
    Logs:
      # Whether logs are enabled or not, reccomended for any problems that occur
      Enabled: true
      # Log the following actions
      Load: true
      Save: true
      Money: true
      Exp: true
      Server: main
    
    # Not used replace with offline uuid maker
    Retrieve_UUID: false
    
    # Placeholder options
    Placeholders:
      # Whether placeholders are enabled or not, will need to be individually enabled
      Enabled: false
      MVDW_Enabled: false
      Clips_Enabled: false
    
    # Gamemode options
    Gamemode:
      # Disable bank when in creative
      Creative_Disabled: true
    
    # Permission options
    Permission:
      # Delay checking permissions
      Delay_Check: false
      # Delay time in seconds
      Delay_Check_Time: 5
    
    # Cleanup on startup of database
    SaveType_Cleanup: true
    
    # AnvilGUI options
    AnvilGUI:
      # Enable AnvilGUI otherwise will use chat
      Enabled: true
    
    # UTF8MB4 options
    UTF8MB4:
      # Force UTF8MB4 (fixes some unicode problems) disable is have errors with mysql
      Forced: true
	  
	# Console logging options
	Console:
	  # Print (useful information, recommended keep set to true)
	  Print: true
	  # Additional info like loading times.
	  Info: true
	  # Print debug messages to console
	  Debug: false
	  # Print error to console
	  Error: true