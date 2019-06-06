# SUDS

Suds is a lightweight SOAP python client for consuming Web Services.

# Features

 * No class generation
 * Provides an object API.
 * Reads wsdl at runtime for encoding/decoding
 * Supports the following SOAP binding styles:
   * {{{Document/Literal}}}
   * RPC/Literal
   * RPC/Encoded
 * Provides objectification of WSDL defined:
    * Types ''(objects)''
    * Enumerations
 * Service and type objects provide inspection via ''print''
 * Supports unicode
 * HTTP authentication
 * ''Basic'' WS-Security

# Documentation

 * [wiki:Documentation Documentation]
 * [http://jortel.fedorapeople.org/suds/doc/ Epydocs]

# Resources

 * Downloads
    * 0.4 GA ^Recommended^
       * [https://fedorahosted.org/releases/s/u/suds/python-suds-0.4.tar.gz tarball]
       * [https://fedorahosted.org/releases/s/u/suds/python-suds-0.4-1.fc14.noarch.rpm RPM] ,,fc14,,
       * [https://fedorahosted.org/releases/s/u/suds/python-suds-0.4-1.fc14.src.rpm SRPM]
    * 0.4.1 Beta ^NOT AVAILABLE^
       * [https://fedorahosted.org/releases/s/u/suds/python-suds-0.4.1.tar.gz tarball]
       * [https://fedorahosted.org/releases/s/u/suds/python-suds-0.4.1-1.fc14.noarch.rpm RPM] ,,fc14,,
       * [https://fedorahosted.org/releases/s/u/suds/python-suds-0.4.1-1.fc14.src.rpm SRPM]
    * [wiki:ReleaseHistory Previous Releases]
       

 * Subversion
   * latest [http://svn.fedorahosted.org/svn/suds/trunk Trunk]
   * svn co http://svn.fedorahosted.org/svn/suds/trunk

 * Samples
   * [http://svn.fedorahosted.org/svn/suds/trunk/tests/public.py public.py]  ''public'' servers ^TRY ME^
   * [http://svn.fedorahosted.org/svn/suds/trunk/tests/rhq.py rhq.py]
   * [http://svn.fedorahosted.org/svn/suds/trunk/tests/axis1.py axis1.py]
   * [http://svn.fedorahosted.org/svn/suds/trunk/tests/axis2.py axis2.py]

 * {{{Distributions/!Mirrors}}}
   * Fedora (14, 15, 16)
   * EPEL (5, 6)
   * [http://pypi.python.org/pypi/suds/0.3.4 PyPI] 
   * Mercurial [http://www.bitbucket.org/mirror/suds/ BitBucket]

 * [https://fedorahosted.org/suds/roadmap Roadmap]
 * [https://fedorahosted.org/suds/wiki/Documentation Getting Started]
 * [wiki:TipsAndTricks Tips & Tricks]
 
# IRC/Email

 * irc.freenode.net/#suds
 * fedora-suds-list@redhat.com
    ''subscribe here'' ( https://www.redhat.com/mailman/listinfo/fedora-suds-list )

# Bug Reporting / Help

All bugs and feature requests a processed through the ticket system.

Because of spam problems, you will need to sign up for a [https://admin.fedoraproject.org/accounts/user/new Fedora Account] which is quick and easy.

To open a new ticket, press the [https://fedorahosted.org/suds/newticket New Ticket] link
int the above tool bar.  Please be sure to include the following items:
 * The version of suds.
 * A public link or copy of the WSDL.
 * A description of the problem including sample code (if possible).

For *help*, there are a number of resources available.  First, look at the [wiki:TipsAndTricks Tips & Tricks] page.  If you can't find help there,
try looking through the [http://svn.fedorahosted.org/svn/suds/trunk/README README] and the [http://svn.fedorahosted.org/svn/suds/trunk/tests/rhq.py Examples].
If none of these resources help, you can post a question on either the mailing list mailto:fedora-suds-list@redhat.com or post a question on the IRC
channel ''irc.freenode.net/#suds''.  When posting a question on the mailing list it *really* helps if you include the items listed for opening a Ticket.
When posting on IRC, it's best to include the ''nick'' of someone on the channel to get someones attention.  At times,
you'll find many people on the channel but they may not notice a post unless their nick is specified.

# Development

''What's going on ...''

 * Release (0.4.1)
    * Target Date: 12-31-2010
    * Planned:
       - TBD
    * Contains:
       - TBD
    * Bug Fixes: 
       - TBD

 * Release (0.4.2)
    * Target Date:
    * Planned:
       - !SimClient invoke !MessagePlugin(s) like !SoapClient for testing.
       - Thread safety
       - Make leading (_) designation of attributes configurable.
    * Contains:
       - TBD
    * Bug Fixes: 
       - TBD

 * [wiki:ReleaseHistory Release History]

### Discussion

 * API^3^ [wiki:Api3Proposal Proposal] ^CLOSED
 
### Contributers

 * Jeff Ortel ''maintainer'' mailto:jortel@redhat.com
 * Jesper Noehr mailto:jesper@noehr.org ''of'' Coniuro http://www.coniuro.com
 * Nathan Van Gheem mailto:vangheem@gmail.com