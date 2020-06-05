
# TapTapSee
[TapTapSee](https://taptapseeapp.com) is made by CloudSight with further enhances to make it specifically used by people who are visually impaired after their development on CamFind (2012) in 2013.
## Flaws by Reviews
### [IOS](https://apps.apple.com/us/app/taptapsee/id567635020)
- People assuming the service would provide wonder via recognition of gender and family member names
- User using it to read number on screen, which works previously but recently it doesn't tell (Benny-I suspect they removed the human workers which used to help to gain more details)
### [Andriod](https://play.google.com/store/apps/details?id=com.msearcher.taptapsee.android)
- Technical issues of it not being able to run on certain devices

# CamFind
The first app made by CloudSightmainly for multi object detection including background, might be made using the whole scene understanding/captioning API that is provided by CloudSight.
Not catered towards visually impaired users.

> CamFind fair worst in App review as compared with TapTapSee

### Notes
From wikipedia: In April 2015, CloudSight evolved CamFind a step further by releasing social network capabilities within the application. The app now features the ability for users to share the items they identify, as well as see the items that others are identifying with CamFind.

# CloudSight API
Cloudsight provides free API service for whole scene understanding/captioning within Google Cloud Platform ([link](https://console.cloud.google.com/marketplace/details/cloudsight-public/cloudsight-whole-scene))
> Benny: There is only one service provided at this time of writing, and it's only for whole scene recognition which I don't think it's capable to understand a single object. Further investigation has to be made to understand the possibility of it being used in the real world context.
## CloudSight Blog
Only recently in April 2020 they release their blog post about the cloudsight API that is being provided on Google Cloud. ([link](https://blog.cloudsight.ai/))


# Google Cloud Vision AI 
Google Cloud themselves provides two products, one is AutoML and another is model creation via pre-trained models. ([link](https://cloud.google.com/vision))

# VizWiz
[VizWiz](https://vizwiz.org/) is an app created by the University of Rochester for crowd-sourcing visual data.
Further investigation has shown that it works the same as CamFind and TapTapSee in the past, but has been stop maintained. Probably due to CloudSight.
It uses WebWorkers which are Amazon mechanical turk to help analysis the images that aren't detectable by the AI, it might be the same system that CloudSight was using for it's development. For current system it's not sure.

# Others
- If you going to make it better, is it something that others need it and how can it solve their pain points.
- The idea of having users being able to add their own recognition might be included in CamFind already
- What direction are we going to lean into moving forward?

### Comments
- TapTapSee and CamFind might be using a SDK that is made specifically by CloudSight on top of their API. Not much data about their API is given as both products show different text, concluding that there is more than one API working. Further more how much of the percentage is helped by human readers.
- Both application still has issues even in 2020 eventhough it has been developed for over 8 years.

# Reference
- A Review of the TapTapSee, CamFind, and Talking Goggles Object Identification Apps for the iPhone ([link](https://www.afb.org/aw/14/7/15675))
- What is This?: A Review of the VizWiz, Digit-Eyes, and LookTel Recognizer Apps for the iPhone ([link](https://www.afb.org/aw/13/4/15820))

> The articles by AFB is in 2012 and 2013, many thing might have changed ever since





