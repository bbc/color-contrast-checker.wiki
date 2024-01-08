Welcome to the color-contrast-checker wiki!
<!DOCTYPE html>
<html>
<head>
    <title>وب سایت شخصی من</title>
    <style>
        body {
            font-family: Arial, sans-serif;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
        }
        h1, h2 {
            color: #333;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>بیوگرافی</h1>
        <p>من ... هستم و در ... زندگی می کنم.</p>

        <h2>رزومه</h2>
        <p>تجربه کاری من شامل ... است.</p>

        <h2>جزئیات تماس</h2>
        <p>شما می توانید با من از طریق ... تماس بگیرید.</p>
    </div>
    <script>
        // اینجا می توانید کد JavaScript خود را قرار دهید
    </script>
</body>
</html>
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "id": "/",
  "title": "Incidents",
  "type": "array",
  "description": "Incident in the public status dashboard",
  "items": {
    "type": "object",
    "properties": {
      "id": {
        "description": "Unique identifier for this incident.",
        "type": "string"
      },
      "number": {
        "description": "Deprecated, please use id instead. The number is a uint64 numeric unique identifier for this incident.",
        "type": "string"
      },
      "begin": {
        "description": "Time in RFC3339 format when this incident started.",
        "type": "string"
      },
      "created": {
        "description": "Time RFC3339 format when the entry was created.",
        "type": "string"
      },
      "end": {
        "description": "Time RFC3339 format when this incident ended.",
        "type": "string"
      },
      "modified": {
        "description": "Time RFC3339 format when this incident is updated.",
        "type": "string"
      },
      "external_desc": {
        "description": "Summary for this incident.",
        "type": "string"
      },
      "updates": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "created": {
              "description": "RFC3339-formatted time when this update was created.",
              "type": "string"
            },
            "modified": {
              "description": "RFC3339-formatted time when the status update was edited.",
              "type": "string"
            },
            "text": {
              "description": "The content of the incident status update.",
              "type": "string"
            },
            "when": {
              "description": "RFC3339-formatted time when this update was created.",
              "type": "string"
            },
            "status": {
              "description": " Service status at the time this status update was posted.",
              "type": "string"
            },
            "affected_locations": {
              "type": "array",
              "description": "List of locations that are affected at the time when the status update was posted.",
              "items": {
                "type": "object",
                "description": "An affected location",
                "properties": {
                  "title": {
                    "description": "Title of the location.",
                    "type": "string"
                  },
                  "id": {
                    "description": "Unique ID for the location.",
                    "type": "string"
                  }
                }
              }
            }
          }
        }
      },
      "most_recent_update": {
        "description": "The most recent update for this incident.",
        "type": "object",
        "properties": {
          "created": {
            "type": "string"
          },
          "modified": {
            "type": "string"
          },
          "text": {
            "type": "string"
          },
          "when": {
            "type": "string"
          },
          "status": {
            "type": "string"
          }
        }
      },
      "status_impact": {
        "description": "Service level impact from this incident.",
        "type": "string"
      },
      "severity": {
        "description": "The severity of this incident (high, medium).",
        "type": "string"
      },
      "affected_products": {
        "type": "array",
        "description": "List of products that were affected by this incident.",
        "items": {
          "type": "object",
          "description": "An affected product",
          "properties": {
            "title": {
              "description": "Title of the product.",
              "type": "string"
            },
            "id": {
              "description": "Unique ID for the product.",
              "type": "string"
            }
          }
        }
      },
      "currently_affected_locations": {
        "type": "array",
        "description": "List of locations that are currently affected by this incident.",
        "items": {
          "type": "object",
          "description": "An affected location",
          "properties": {
            "title": {
              "description": "Title of the location.",
              "type": "string"
            },
            "id": {
              "description": "Unique ID for the location.",
              "type": "string"
            }
          }
        }
      },
      "previously_affected_locations": {
        "type": "array",
        "description": "List of locations that were previously affected by this incident.",
        "items": {
          "type": "object",
          "description": "An affected location",
          "properties": {
            "title": {
              "description": "Title of the location.",
              "type": "string"
            },
            "id": {
              "description": "Unique ID for the location.",
              "type": "string"
            }
          }
        }
      },
      "service_key": {
        "description": "Deprecated, use affected_products instead. Unique ID for the product affected by this incident.",
        "type": "string"
      },
      "service_name": {
        "description": "Deprecated, use affected_products instead. Name of the product affected by this incident.",
        "type": "string"
      },
      "uri": {
        "description": "URI for this incident on the Status Dashboard.",
        "type": "string"
      }
    }
  }
}# ![                                  Apache License                            Version 2.0, January 2004                         http://www.apache.org/licenses/     TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION     1. Definitions.        "License" shall mean the terms and conditions for use, reproduction,       and distribution as defined by Sections 1 through 9 of this document.        "Licensor" shall mean the copyright owner or entity authorized by       the copyright owner that is granting the License.        "Legal Entity" shall mean the union of the acting entity and all       other entities that control, are controlled by, or are under common       control with that entity. For the purposes of this definition,       "control" means (i) the power, direct or indirect, to cause the       direction or management of such entity, whether by contract or       otherwise, or (ii) ownership of fifty percent (50%) or more of the       outstanding shares, or (iii) beneficial ownership of such entity.        "You" (or "Your") shall mean an individual or Legal Entity       exercising permissions granted by this License.        "Source" form shall mean the preferred form for making modifications,       including but not limited to software source code, documentation       source, and configuration files.        "Object" form shall mean any form resulting from mechanical       transformation or translation of a Source form, including but       not limited to compiled object code, generated documentation,       and conversions to other media types.        "Work" shall mean the work of authorship, whether in Source or       Object form, made available under the License, as indicated by a       copyright notice that is included in or attached to the work       (an example is provided in the Appendix below).        "Derivative Works" shall mean any work, whether in Source or Object       form, that is based on (or derived from) the Work and for which the       editorial revisions, annotations, elaborations, or other modifications       represent, as a whole, an original work of authorship. For the purposes       of this License, Derivative Works shall not include works that remain       separable from, or merely link (or bind by name) to the interfaces of,       the Work and Derivative Works thereof.        "Contribution" shall mean any work of authorship, including       the original version of the Work and any modifications or additions       to that Work or Derivative Works thereof, that is intentionally       submitted to Licensor for inclusion in the Work by the copyright owner       or by an individual or Legal Entity authorized to submit on behalf of       the copyright owner. For the purposes of this definition, "submitted"       means any form of electronic, verbal, or written communication sent       to the Licensor or its representatives, including but not limited to       communication on electronic mailing lists, source code control systems,       and issue tracking systems that are managed by, or on behalf of, the       Licensor for the purpose of discussing and improving the Work, but       excluding communication that is conspicuously marked or otherwise       designated in writing by the copyright owner as "Not a Contribution."        "Contributor" shall mean Licensor and any individual or Legal Entity       on behalf of whom a Contribution has been received by Licensor and       subsequently incorporated within the Work.     2. Grant of Copyright License. Subject to the terms and conditions of       this License, each Contributor hereby grants to You a perpetual,       worldwide, non-exclusive, no-charge, royalty-free, irrevocable       copyright license to reproduce, prepare Derivative Works of,       publicly display, publicly perform, sublicense, and distribute the       Work and such Derivative Works in Source or Object form.     3. Grant of Patent License. Subject to the terms and conditions of       this License, each Contributor hereby grants to You a perpetual,       worldwide, non-exclusive, no-charge, royalty-free, irrevocable       (except as stated in this section) patent license to make, have made,       use, offer to sell, sell, import, and otherwise transfer the Work,       where such license applies only to those patent claims licensable       by such Contributor that are necessarily infringed by their       Contribution(s) alone or by combination of their Contribution(s)       with the Work to which such Contribution(s) was submitted. If You       institute patent litigation against any entity (including a       cross-claim or counterclaim in a lawsuit) alleging that the Work       or a Contribution incorporated within the Work constitutes direct       or contributory patent infringement, then any patent licenses       granted to You under this License for that Work shall terminate       as of the date such litigation is filed.     4. Redistribution. You may reproduce and distribute copies of the       Work or Derivative Works thereof in any medium, with or without       modifications, and in Source or Object form, provided that You       meet the following conditions:        (a) You must give any other recipients of the Work or           Derivative Works a copy of this License; and        (b) You must cause any modified files to carry prominent notices           stating that You changed the files; and        (c) You must retain, in the Source form of any Derivative Works           that You distribute, all copyright, patent, trademark, and           attribution notices from the Source form of the Work,           excluding those notices that do not pertain to any part of           the Derivative Works; and        (d) If the Work includes a "NOTICE" text file as part of its           distribution, then any Derivative Works that You distribute must           include a readable copy of the attribution notices contained           within such NOTICE file, excluding those notices that do not           pertain to any part of the Derivative Works, in at least one           of the following places: within a NOTICE text file distributed           as part of the Derivative Works; within the Source form or           documentation, if provided along with the Derivative Works; or,           within a display generated by the Derivative Works, if and           wherever such third-party notices normally appear. The contents           of the NOTICE file are for informational purposes only and           do not modify the License. You may add Your own attribution           notices within Derivative Works that You distribute, alongside           or as an addendum to the NOTICE text from the Work, provided           that such additional attribution notices cannot be construed           as modifying the License.        You may add Your own copyright statement to Your modifications and       may provide additional or different license terms and conditions       for use, reproduction, or distribution of Your modifications, or       for any such Derivative Works as a whole, provided Your use,       reproduction, and distribution of the Work otherwise complies with       the conditions stated in this License.     5. Submission of Contributions. Unless You explicitly state otherwise,       any Contribution intentionally submitted for inclusion in the Work       by You to the Licensor shall be under the terms and conditions of       this License, without any additional terms or conditions.       Notwithstanding the above, nothing herein shall supersede or modify       the terms of any separate license agreement you may have executed       with Licensor regarding such Contributions.     6. Trademarks. This License does not grant permission to use the trade       names, trademarks, service marks, or product names of the Licensor,       except as required for reasonable and customary use in describing the       origin of the Work and reproducing the content of the NOTICE file.     7. Disclaimer of Warranty. Unless required by applicable law or       agreed to in writing, Licensor provides the Work (and each       Contributor provides its Contributions) on an "AS IS" BASIS,       WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or       implied, including, without limitation, any warranties or conditions       of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A       PARTICULAR PURPOSE. You are solely responsible for determining the       appropriateness of using or redistributing the Work and assume any       risks associated with Your exercise of permissions under this License.     8. Limitation of Liability. In no event and under no legal theory,       whether in tort (including negligence), contract, or otherwise,       unless required by applicable law (such as deliberate and grossly       negligent acts) or agreed to in writing, shall any Contributor be       liable to You for damages, including any direct, indirect, special,       incidental, or consequential damages of any character arising as a       result of this License or out of the use or inability to use the       Work (including but not limited to damages for loss of goodwill,       work stoppage, computer failure or malfunction, or any and all       other commercial damages or losses), even if such Contributor       has been advised of the possibility of such damages.     9. Accepting Warranty or Additional Liability. While redistributing       the Work or Derivative Works thereof, You may choose to offer,       and charge a fee for, acceptance of support, warranty, indemnity,       or other liability obligations and/or rights consistent with this       License. However, in accepting such obligations, You may act only       on Your own behalf and on Your sole responsibility, not on behalf       of any other Contributor, and only if You agree to indemnify,       defend, and hold each Contributor harmless for any liability       incurred by, or claims asserted against, such Contributor by reason       of your accepting any such warranty or additional liability.     END OF TERMS AND CONDITIONS     APPENDIX: How to apply the Apache License to your work.        To apply the Apache License to your work, attach the following       boilerplate notice, with the fields enclosed by brackets "[]"       replaced with your own identifying information. (Don't include       the brackets!)  The text should be enclosed in the appropriate       comment syntax for the file format. We also recommend that a       file or class name and description of purpose be included on the       same "printed page" as the copyright notice for easier       identification within third-party archives.     Copyright 2019 BBC     Licensed under the Apache License, Version 2.0 (the "License");    you may not use this file except in compliance with the License.    You may obtain a copy of the License at         http://www.apache.org/licenses/LICENSE-2.0     Unless required by applicable law or agreed to in writing, software    distributed under the License is distributed on an "AS IS" BASIS,    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.    See the License for the specific language governing permissions and    limitations under the License.](id>https://www.wikidata.org/w/api.php?action=feedrecentchanges&days=7&feedformat=atom&hidebots=1&hidecategorization=1&limit=50&target=User%3AKosboot&urlversion=1</id> <title>Wikidata - Changes related to "User:Kosboot" [en]</title> <link rel="self" type="application/atom+xml" href="https://www.wikidata.org/w/api.php?action=feedrecentchanges&days=7&feedformat=atom&hidebots=1&hidecategorization=1&limit=50&target=User%3AKosboot&urlversion=1"/> <link rel="alternate" type="text/html" href="https://www.wikidata.org/wiki/Special:RecentChangesLinked"/> <updated>2023-09-26T09:11:38Z</updated> <subtitle>Related changes</subtitle> <generator>MediaWiki 1.41.0-wmf.27</generator> <entry> <id>https://www.wikidata.org/w/index.php?title=Wikidata:WikiProject_Music/Statistics/Works_by_form&diff=1980979157&oldid=1976491450</id> <title>Wikidata:WikiProject Music/Statistics/Works by form</title> <link rel="alternate" type="text/html" href="https://www.wikidata.org/w/index.php?title=Wikidata:WikiProject_Music/Statistics/Works_by_form&diff=1980979157&oldid=1976491450"/> <updated>2023-09-24T20:52:42Z</updated> <summary type="html"><p>Weekly update of property usage stats</p> <a href="//www.wikidata.org/w/index.php?title=Wikidata:WikiProject_Music/Statistics/Works_by_form&amp;diff=1980979157&amp;oldid=1976491450">Show changes</a></summary> <author> <name>InteGraalityBot</name> </author> </entry> <entry> <id>https://www.wikidata.org/w/index.php?title=Wikidata:WikiProject_LD4_Wikidata_Affinity_Group/Affinity_Group_Calls&diff=1979594722&oldid=1930106527</id> <title>Wikidata:WikiProject LD4 Wikidata Affinity Group/Affinity Group Calls</title> <link rel="alternate" type="text/html" href="https://www.wikidata.org/w/index.php?title=Wikidata:WikiProject_LD4_Wikidata_Affinity_Group/Affinity_Group_Calls&diff=1979594722&oldid=1930106527"/> <updated>2023-09-22T18:10:31Z</updated> <summary type="html"><p><span dir="auto"><span class="autocomment">Upcoming Call</span></span></p> <table style="background-color: #fff; color: #202122;" data-mw="interface"> <col class="diff-marker" /> <col class="diff-content" /> <col class="diff-marker" /> <col class="diff-content" /> <tr class="diff-title" lang="en"> <td colspan="2" style="background-color: #fff; color: #202122; text-align: center;">← Older revision</td> <td colspan="2" style="background-color: #fff; color: #202122; text-align: center;">Revision as of 18:10, 22 September 2023</td> </tr><tr><td colspan="4" class="diff-multi" lang="en">(5 intermediate revisions by the same user not shown)</td></tr><tr> <td colspan="2" class="diff-lineno">Line 9:</td> <td colspan="2" class="diff-lineno">Line 9:</td> </tr> <tr> <td class="diff-marker"></td> <td style="background-color: #f8f9fa; color: #202122; font-size: 88%; border-style: solid; border-width: 1px 1px 1px 4px; border-radius: 0.33em; border-color: #eaecf0; vertical-align: top; white-space: pre-wrap;"><br /></td> <td class="diff-marker"></td> <td style="background-color: #f8f9fa; color: #202122; font-size: 88%; border-style: solid; border-width: 1px 1px 1px 4px; border-radius: 0.33em; border-color: #eaecf0; vertical-align: top; white-space: pre-wrap;"><br /></td> </tr> <tr> <td class="diff-marker"></td> <td style="background-color: #f8f9fa; color: #202122; font-size: 88%; border-style: solid; border-width: 1px 1px 1px 4px; border-radius: 0.33em; border-color: #eaecf0; vertical-align: top; white-space: pre-wrap;"><div>== Upcoming Call ==</div></td> <td class="diff-marker"></td> <td style="background-color: #f8f9fa; color: #202122; font-size: 88%; border-style: solid; border-width: 1px 1px 1px 4px; border-radius: 0.33em; border-color: #eaecf0; vertical-align: top; white-space: pre-wrap;"><div>== Upcoming Call ==</div></td> </tr> <tr> <td colspan="2" class="diff-empty diff-side-deleted"></td> <td class="diff-marker" data-marker="+"></td> <td style="color: #202122; font-size: 88%; border-style: solid; border-width: 1px 1px 1px 4px; border-radius: 0.33em; border-color: #a3d3ff; vertical-align: top; white-space: pre-wrap;"><div>2023-10-13: [https://docs.google.com/document/d/1ni0d5qbFZsCQIBtjJzl9X8V7cwLN01gv1MvZ7zpntYU/edit Lars Willighagen on citation.js.org, Wikidata, and plans for more linked data]</div></td> </tr> <tr> <td class="diff-marker" data-marker="−"></td> <td style="color: #202122; font-size: 88%; border-style: solid; border-width: 1px 1px 1px 4px; border-radius: 0.33em; border-color: #ffe49c; vertical-align: top; white-space: pre-wrap;"><br /></td> <td colspan="2" class="diff-empty diff-side-added"></td> </tr> <tr> <td class="diff-marker"><a class="mw-diff-movedpara-left" title="Paragraph was moved. Click to jump to new location." href="#movedpara_5_0_rhs">&#x26AB;</a></td> <td style="color: #202122; font-size: 88%; border-style: solid; border-width: 1px 1px 1px 4px; border-radius: 0.33em; border-color: #ffe49c; vertical-align: top; white-space: pre-wrap;"><div><a name="movedpara_3_0_lhs"></a><del style="font-weight: bold; text-decoration: none;">We will be joining the LD4 Conference on Thursday, July 13th (10am PST/1pm EST) with a</del> [https://docs.google.com/document/d/16BinQcbUSBJWH8CWxfWuKudUFNKZM-Y6eEHRJeylEBQ/edit<del style="font-weight: bold; text-decoration: none;">''</del> Community Intro and Round 2 of <del style="font-weight: bold; text-decoration: none;">''</del>What's Your Wikidata Passion?<del style="font-weight: bold; text-decoration: none;">''</del>] </div></td> <td colspan="2" class="diff-empty diff-side-added"></td> </tr> <tr> <td class="diff-marker" data-marker="−"></td> <td style="color: #202122; font-size: 88%; border-style: solid; border-width: 1px 1px 1px 4px; border-radius: 0.33em; border-color: #ffe49c; vertical-align: top; white-space: pre-wrap;"><br /></td> <td colspan="2" class="diff-empty diff-side-added"></td> </tr> <tr> <td class="diff-marker" data-marker="−"></td> <td style="color: #202122; font-size: 88%; border-style: solid; border-width: 1px 1px 1px 4px; border-radius: 0.33em; border-color: #ffe49c; vertical-align: top; white-space: pre-wrap;"><div>We are currently taking a break from hosting Tuesday Group Calls. Our regular schedule will resume on October 3, 2023.</div></)