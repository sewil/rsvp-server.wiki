# Commands
```
<findtype> <value> -- Find a user based on the information given.
findtype:
 - userid -- value is the userid
 - charname -- value is a character name
 - charid -- value is the character id
<banreason> -- Enter a banreason
- 1 / ct / h / hack/ hax -- Ban for hack reason
- 2 / bot / botting / macro -- Ban for macro reason
- 3 / promo / ad / ads / advertisement -- Ban for ads
- 4 / haras / harasment / harass / harassment -- Ban for harassment
- 5 / trol / trolling / curse / badlanguage -- Ban for cursing
- 6 / scamming / scam -- Ban for scamming
- 7 / ks / mc / multiclient / misconduct -- Ban for misconduct
- 8 / sell / rwt / irlmoney -- Ban for illegal cash transaction
- 9 / moneyloundry / icash -- Ban for illegal charging/funding. (including typo)
```
# level 1
## /m, /map, /goto
```
/m -- Show current mapid
/m <mapid> -- Go to given mapid
/m here -- Rejoin the map
/m town -- Go to the map's town (eg henesys from hhg1)
/m <mapid|here|town> <charname> -- Invoke the effect on the given character, eg teleport Noob to town with /m town Noob
```
## /chase, /warp, /warpto
```
/chase <charname> -- Teleport to the given character
```
## /randomchase, /randomchaseall
```
/randomchase -- Teleport to a random character in this channel
/randomchaseall -- Teleport to a random character, including GMs, in this channel
```
## /chasehere, /warphere
```
/chasehere <charname> -- Teleport the given character to yourself
```
## /online
```
/online -- Report players online
```
Example:
```
Players online (2):
Playing (3): player1, player2, player3
AFK (1): sleeper
Husk (2): FMShop1, FMShop2
GMs: Diamondo25
```
## /dc, /kick
```
/dc <charname> -- disconnect the character
```
## /banhelp
```
/banhelp -- Show ban explanation
```
## /permban, /permaban
```
/permban <findtype> <value> (banreason) -- Permaban something 
```
## /suspend, /tempban, /ban
```
/suspend <findtype> <value> <hours> (banreason) -- Ban something for <hours> hours
```
## /unban
```
/unban <findtype> <value> -- Unban something
```
## /muteban, /mute
```
/muteban <findtype> <value> <hours> (mutereason) -- Mute something for the given hours
```
## /unmute
```
/unmute <findtype> <value> -- Unmute something
```
## /hackmute
```
/hackmute <charname> <hours> -- Mute hack warnings for the given hours
```
## /hackunmute
```
/hackunmute <charname> -- Stop muting hack warnings
```
## /movetracepet, /movetraceplayer, /movetracemob, /movetracesummon
```
/movetraceplayer <findtype> <value> <amount> -- Packettrace the given character for the given type, for x amount of packets
```
## /w, /warn
```
/w <charname> <message...> -- Send a warning popup to the given character
```
## /wm, /warnmap
```
/wm <message...> -- Send a warning popup to all characters in the map
```
## /maxskills
```
/maxskills -- Get max skill level of all skills, except GM Hide
```
## /job
```
/job <jobid> -- Change job to the given jobid, eg 500 for GM
```
## /mp, /hp, /str, /dex, /int, /luk, /ap, /sp, /lvl, /level
```
/.. <value> -- Change your stat to the given value 
```
## /addsp
```
/addsp <amount> -- Add <amount> SP to your character
```
## /maxslots
```
/maxslots -- Get all inventory slots maxed to 100
```
## /maxstats
```
/maxstats -- Get 30k HP, MP, luk, str, int, dex, and 2000 SP
```
## /pos, /pos1, /pos2, /pos3
```
/pos -- Report your current location
```
## /undercover
```
/undercover <0|1> -- Toggle being undercover, hiding your GM effects and always stay unhidden
```
## /autohide
```
/autohide <0|1> -- Toggle if you autohide when changing maps
```
## /h, /hide
```
/h <0|1> -- Toggle hide
```
## /guildreload
```
/guildreload -- Reload guild data from database
```
## /whowashere
```
/whowashere -- Report which players have been in the current map
```
## /run, /runscript
```
/runscript <scriptname> -- Execute npc script
```
## /event
```
/event -- Start "event" script
```
## /discordmsg
```
/discordmsg <msg...> -- Send a discord trace message
```
## /itemcount
```
/itemcount <itemid> -- Report how much of <itemid> you have
```
## /god, /godmode
```
/god <0|1> -- Nullify the damage taken
```
## /fd, /fixeddamage, /fixdamage, /fixdam, /fixeddmg
```
/fd <amount> -- Change the damage shown to other characters as the given amount. Set to -1 to disable.
```
## /fart
```
/fart -- Create a poisonmyst cloud on your location
```
## /reset, /resetmap
```
/reset <0|1> -- Trigger map reset, and optionally shuffle reactors
```
## /memo, /sendmemo
```
/memo <charname> <msg...> -- Send memo to the character
```
## /renameplayer, /renamechar, /charrename
```
/renameplayer <oldname> <newname> -- Apply namechange
```
## /utf8test
```
/utf8test -- Show popup for testing UTF-8 characters
```
## /lookup
```
/lookup <item|equip|map|mob|quest|npc> <search string> -- Look up IDs for an object from a search string.
```
# level 2
## /create, /item
```
/create <itemid> <amount> -- Give yourself the x amount of itemid.
/create <itemid> <fill|full|max>  -- Give yourself full slots of the itemid.
```
## /summon, /spawn
```
/summon <mobid> (amount) -- Summon 1 or amount of mobid
```
## /varset
TODO
```
/varset 
```
## /npcvarset
```
/npcvarset <npcid> <variable> <value> -- Set the NPC variable
```
## /npcvarget
```
/npcvarget <npcid> <variable> -- Print the NPC variable
```
## /qrget
```
/qrget <charname|me> <questid> -- Fetch the QuestRecord value from the character for the given quest
```
## /qrset
```
/qrset <charname|me> <questid> <value> -- Set the QuestRecord value from the character for the given quest
```
## /qrdel, /qrremove, /qrunset
```
/qrdel <charname|me> <questid> -- Remove QuestRecord from the character
```
## /fsnokick
```
/fsnokick <0|1> -- Toggle minimum party member fieldset stop logic, only works for Party1 and Party3 fieldsets. User has to be in the fieldset. Sets nokick variable to either 0 or 1
```
## /fsvarset
```
/fsvarset <key> <value> -- Set the variable <key> to <value> of the current FieldSet
```
## /fsvarget
```
/fsvarget <key> -- Get the variable <key> to <value> of the current FieldSet
```
## /d, /delete
```
/d <inv> -- Delete the first item in the inventory <inv> (from 0 to 4)
```
## /cleardrops
```
/cleardrops -- Delete all drops
```
## /dropinfo
```
/dropinfo mob <mobid> -- Show drops for the given mob
/dropinfo item <itemid> -- Show which drops drop the given item
```
## /killmobs, /killall
```
/killmobs (withdrops, default 0) (forced, default 1) -- Kill all mobs in the map. withdrops=1 for dropping items etc, forced=1 for disabling respawn (eg zakum1 -> zakum2)
```
## /killalldmg, /killmobsdmg
```
/killmobsdmg (dmg, default 0)  (withdrops, default 0) (forced, default 1) -- Kill all mobs and show damage (or heal, if dmg is negative)
```
## /dmgall
```
/dmgall (dmg, default 1337) -- Hit all mobs with the given damage
```
## /mapnotice
```
/mapnotice <msg...> -- Show notice dialog to all players in map
```
## /reloadeventdate, /reloadlimitedname
```
/reloadeventdate -- Reload EventDate.img
```
## /events, /listevents
```
/events -- Show current state of the events programmed in EventDate.img
```
## /ditto, /datto
```
/ditto <charname|charid> -- Start immitation of the given player
/datto -- Stop immitation
```
## /memoryautoban
```
/memoryautoban <0|1> -- Toggle memory autobans
```
## /relog, /reconnect
```
/relog -- Reconnect to the channel
```
## /notice
```
/notice <msg...> -- Show Notice dialog to all players in channel
```
## /setsp
```
/setsp <skillid> <amount|max> -- Change skill level
```
## /job, /ap, /sp, /addsp
(duplicate)
## /heal
```
/heal -- Heal yourself to max HP and MP
```
## /giveexp
```
/giveexp <amount> - Add EXP of the given amount
```
## /mesos
```
/mesos <amount> -- Change mesos amount
```
## /pton, /ptoff
```
/pton <portalname> -- Enable given portal in map
/ptoff <portalname> -- Disable given portal in map
```
## /portals
```
/portals -- Show portals in range
```
## /eventreset
```
/eventreset -- Reset event participation time of the current character to 2010
```
## /oldevent, /oldevents, /oldeventshelp
```
/oldevent -- Show GM explanation for GMs
```
## /eventdesc
```
/eventdesc -- Show event description dialog, with the text from the map img
```

## /givemapcash, /givemapmapleppoints
## /givemapcash, /givemapmaplepoints
```
/givemapcash <amount> -- Give everyone in the current map <amount> cash
/givemapmaplepoints <amount> -- Give everyone in the current map <amount> maple points
```


## /givemaplepoints, /givemapleppoints
## /givecash, /givemaplepoints
```
/givecash <charname> <amount> -- Give the character <amount> cash
/givemaplepoints <charname> <amount> -- Give the character <amount> maple points
```
## /givecredits
```
/givecredits <charname> <rate> <creditType> <amount> <comment...> -- Give the character credits to use for EXP rate etc.
```
## /givecreditsmap
```
/givecreditsmap <rate> <creditType> <amount> <comment...> -- Give the whole map credits
```
## /fson, /fsoff, /fsfinish, /fsinfo
```
/fsoff -- Disable fieldsets in channel
/fson -- Enable fieldsets in channel
/fsfinish -- Stop all fieldsets (kick people out etc) in channel
/fsinfo <fieldset> -- Show information of the given fieldset
```
## /fssettimeout, /fstimeout
```
/fssettimeout <seconds> -- Change the fieldset timeout (timer in top) to the given seconds in the current fieldset
```
## /dcall
```
/dcall -- Kick everyone
```
## /reactors
```
/reactors -- Show reactors in map
```
## /nextreactorstate
```
/nextreactorstate <reactorIdx> <eventId> -- Force reactor in new state, eg opening zakum door
```
# Level 3
## /shutdown
```
/shutdown (seconds) -- Start channel shutdown
```
## /clock
```
/clock <seconds> -- Show timer in map
```
## /header
```
/header -- Remove scrolling header
/header <msg...> -- Show scrolling header
```
## /headernotice, /noticeheader
```
/headernotice <msg...> -- Show notice + set scrolling header
```
## /packet
```
/packet <bytes...> -- Send packet to yourself
```
## /typedpacket
```
/typedpacket -- Advanced packet writer
```
## /drop
```
/drop <itemid> (amount, default 1) -- Drop the item
```
## /droptext
```
/droptext <0 (red)| 1 (green)> <msg...> -- Drop xmas letters
```
## /toggleportal
```
/toggleportal -- Enable or disable portals in map
```
## /save, /saveall
```
/save -- Save the current user
/saveall -- Save all users
```
## /petname
```
/petname <name> -- Change spawned pets name
```
## /vac
```
/vac -- Loot all items
/vac pet -- Make pet loot all items
/vac mob -- Make random mobs loot all items
```
## /mobinfo
```
/mobinfo -- Show mob spawn info of the current map, eg capacity
```
## /mobgenlimit
```
/mobgenlimit <amount> -- Change the mob capacity to the given amount
```
## /mobchase
```
/mobchase <charname> -- Make all mobs in current map warp towards and chase the player
```
## /npcreload, /reloadnpc, /scriptreload, /reloadscript
```
/npcreload <scriptname> (to all channels, default 0) -- Reload the given script
```
## /scriptupdate, /updatescripts, /gitpull, /gitupdate
```
/scriptupdate -- Execute a git pull on the scripts folder
```
## /csreload, /cashshopreload, /reloadcs, /reloadcashshop
```
/csreload -- Tell the cashshop that it should reload its hot items etc.
```
## /reloadevents, /eventsreload
```
/reloadevents -- Tell world to reload the Events.img file
```
## /creditexclreload, /reloadcreditexcl
```
/creditexclreload -- Reload CreditExcl.img, which contains the maps that should not count for Credit usage
```
## /flushlogs
```
/flushlogs -- Force flush of logs
```
## /avatartest, /avatartestpacket
```
/avatartest -- Create a clone of yourself
```
## /guildrename
```
/guildrename <oldname|id> <newname> -- Apply guild rename
```
## /guildlogo
```
/guildlogo <guildname|id> <background> <backgroundColor> <foreground> <foregroundColor> -- Change the guild icon
```
## /guilddisband
```
/guilddisband <guildname|id> -- Force disband guild
```
## /tempstatviewtest
```
/tempstatviewtest -- give tons of buffs
```
## /fulldebuff
```
/fulldebuff -- Remove all buffs
```
## /loadhusk
```
/loadhusk <charid> -- Load the character in as a husk
```
## /ipban
```
/ipban <ip> -- IP ban a user.
```
# Client commands
## Admin
### /track
```
/track <user> -- Track the user across maps, channels
```
### /stoptracking
```
/stoptracking -- Stop the user tracking
```
### /m, /map
```
/m <mapname or id> -- Warp to map
```
## Regular
### /clear
```
/clear - Clear chat
```
### /debugdc
```
/debugdc -- Toggle internal logging of DC events
```
### /pain
```
/pain -- just see for yourself
```