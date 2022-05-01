Current API functions are as followed:

`    fun supplyColoredNames() : CompletableFuture<String> {
        return CompletableFuture.supplyAsync {
            Bukkit.getOnlinePlayers()
                .sortedBy {
                        quickFindProfile(it.uniqueId)?.getCurrentRank()!!.weight
                }.reversed()
                .joinToString(", ") {
                    getRankDisplay(it.uniqueId)
                }
        }
    }`

supplyColoredNames is a function used to fetch every colored name efficiently and easily. Since it is in a completable future form use `supplyColoredNames().get()` to get the value

`    fun quickFindProfile(uuid: UUID) : GameProfile? {
        return ProfileGameService.quickFind(uuid)
    }`

This function finds the profile super easily without having to filter through the actual profile service. This uses the quickFind function which uses redis and mongo to it's advantage to deliver short fetching times.



