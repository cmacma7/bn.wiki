temporary solution
1. When load group list, need to fetch all the station info and store into global.groupinfo, so that we don't need to fetch station info each time when showing the group details.
2. When update/delete station, we can use the global.groupinfo to find the groupId that the station belong to, so that we can touch the group lastUpdate if we update/delete a station that belong to the group. Once the group lastUpdate changed, the system suppose to flush the groupInfo in the cache during the system load group ( the system will check group version when load group).

Final solution for sync local cache.

the lastUpdate will become a  groupVersion_stationId_stationVersion_stationId_stationVersion.... format.
if user delete/update a station, DB will be triggered and [change the station version (or just delete), then find the groups that own the station, and change the lastUpdate of that groups].
when group load, the system will get the lastUpdate of the group and compare with its local version. The system suppose to load add/update stations and update the local cache, find deleted stations and delete from the cache.
Same mechanism apply to station and notes.