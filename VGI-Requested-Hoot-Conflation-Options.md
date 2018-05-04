A summary of Hootenanny conflation options requested by VGI since Spring 2017.

Name | In UI | Enabled By Default | Conflation Type | Description | VGI | Hoot | PR | Completed | Released | Verified | Note
------------ | ----------- | ------------ | ------------  | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------ | ------------
Review If Matched Types | yes | no | POI to Polygon | [description](https://github.com/ngageoint/hootenanny/issues/1410#issuecomment-368062749) | [402](https://github.com/DigitalGlobe/VGI-team-repo/issues/402) | [1410](https://github.com/ngageoint/hootenanny/issues/1410) | [1505](https://github.com/ngageoint/hootenanny/pull/1505) | 4/11/17 | 0.2.33 | no | critical bug fixed in 0.2.39
 Ignore Type If Name Present | yes | no | POI to POI | [description](https://github.com/ngageoint/hootenanny/issues/1409#issuecomment-368063185) | [402](https://github.com/DigitalGlobe/VGI-team-repo/issues/402) | [1409](https://github.com/ngageoint/hootenanny/issues/1409) | [1506](https://github.com/ngageoint/hootenanny/pull/1506) | 4/12/17 | 0.2.33 | no
POI Polygon Disable Same Source Conflation | yes | no | POI to polygon | [description](https://github.com/ngageoint/hootenanny/issues/2104#issuecomment-368063771) | [1110](https://github.com/DigitalGlobe/VGI-team-repo/issues/1110) | [2104](https://github.com/ngageoint/hootenanny/issues/2104) | [2131](https://github.com/ngageoint/hootenanny/pull/2131) | 2/8/18 | 0.2.39 | no
Review Non 1:1 Building Matches | yes | no | Building | [description](https://github.com/ngageoint/hootenanny/pull/2154#issuecomment-366243885) | [1282](https://github.com/DigitalGlobe/VGI-team-repo/issues/1282) | [2098](https://github.com/ngageoint/hootenanny/issues/2098) | [2154](https://github.com/ngageoint/hootenanny/pull/2154) | 2/16/18 | 0.2.39 | no
Always Review If Secondary Feature Newer | yes | no | Building | [description](https://github.com/ngageoint/hootenanny/pull/2154#issuecomment-365792135) | [1267](https://github.com/DigitalGlobe/VGI-team-repo/issues/1267) | [2100](https://github.com/ngageoint/hootenanny/issues/2100) | [2154](https://github.com/ngageoint/hootenanny/pull/2154) | 2/16/18 | 0.2.39 | no
Add Review Tags To Individual Features | yes | no | N/A (under General Options) | [description](https://github.com/ngageoint/hootenanny/pull/2154#issuecomment-366307109) | [1282](https://github.com/DigitalGlobe/VGI-team-repo/issues/1282) | [2102](https://github.com/ngageoint/hootenanny/issues/2102) | [2154](https://github.com/ngageoint/hootenanny/pull/2154) | 2/16/18 | 0.2.39 | no
Review Multi-Use Buildings | yes | no | POI to Polygon | [description](https://github.com/ngageoint/hootenanny/pull/2174#issuecomment-366807670) | [483](https://github.com/DigitalGlobe/VGI-team-repo/issues/483) | [2163](https://github.com/ngageoint/hootenanny/issues/2163) | [2174](https://github.com/ngageoint/hootenanny/pull/2174) | 2/20/18 | 0.2.39 | no
Auto Network Rubber Sheeting | yes | yes | Road | [description](https://github.com/DigitalGlobe/VGI-team-repo/issues/1209#issuecomment-368935341) | [1209](https://github.com/DigitalGlobe/VGI-team-repo/issues/1209) | [684](https://github.com/ngageoint/hootenanny/issues/684) | [2148](https://github.com/ngageoint/hootenanny/pull/2148) | 2/28/18 | 0.2.39 | no
Keep More Complex Geometry When Auto Merging | yes | yes | Building | [description](https://github.com/ngageoint/hootenanny/issues/2226#issuecomment-373060144) | [1282](https://github.com/DigitalGlobe/VGI-team-repo/issues/1282) | [2226](https://github.com/ngageoint/hootenanny/issues/2226) | [2251](https://github.com/ngageoint/hootenanny/pull/2251) | 3/19/18 | pending | no

Related:

* #2035 - area to area
* #684 - rubber sheet error message
* rubbersheeting on network by default
* #2227 - building merging service
* #2228 - poi/poly review description
* #2335 - poi/poly auto-merge
* #2134 - poi/poly note field
* #2322 - poi/poly address contradictions
* #2333 - poi/poly review reduction
* poi/poly keep closest match only
* implicit tagging
* mismatching config options

