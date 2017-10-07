# Requirements of Scheduling

As doodle does not provide an API (anymore), we need to have at least the following:

* ! anonymous participants (no registration needed)
* ! hidden choices
* ! single choice only (each participant makes 1 + each option only for 1 participant)
* - gmail integration
* - send invitations via mail


# Doodle Integration

the very same window is used for creating doodles, and inviting to (existing) doodles.

ad inviting people (while creating or afterwards) lists people smartly: based on treatment bar (days, inferred by client cat.)

all data is stored in local DB (doodle poll, invited clients)

window listing all doodle polls so far (dig deep view?); at least required to resend invitations.

## Preferences

* doodle api key
* gcal calender name (gadsu_poll)
* doodle invitation mail - subject & body (same as for gcal sync, use freemarker)

## Flow

* hit menu bar item "Create Doodle"
    * requires proper preferences set
* hit scan button -> lists found calender entries
* enter doodle poll name (stored semi-persistently in "recent fields" ... could be inferred: "17/3/1")
* enter doodle poll description (stored semi-persistently in "recent fields")
* // common doodle settings are set statically in code (hidden poll, limit option to 1)

optional invite (placed in window seperately down below; only enabled if gmail configured properly):

* list clients: client.contact.mail, client.wantsReceiveMails, not yet invited; sorted by treatment bar
* hit "send" button (persist data, make impossible to send same invitation to same client)

# misc

which will then use doodle's API to generate events where people can register for appointments.

also creates dates in google calender.

somehow figure out how confirmed dates are marked as such in google calender and then auto-import will catch them and import in gadsu.

# Resources

* this is all what doodle offers currently (?): http://support.doodle.com/customer/en/portal/articles/664212-doodle-wizard-api
* hier steht, dass es sowas wie eine ReST api gibt (gab?): https://www.researchgate.net/figure/221022520_fig15_Figure-2-2-Simple-Doodle-REST-API
* ReST api used to work (5 years ago): https://github.com/fabrik42/activedoodle/blob/master/src/activedoodle/DoodlePoll.java

