<pre>
{
    "variables": {
        "variable1": "Team Red",
        "variable2": "Team Blue",
        "someVariable": 13,
        "otherVariable": 3.14
    },
    "type": "finalized",
    "version": 1.5,
    "arena": {
        "name": "Arena Name",
        "type": "TeamArena",
        "minimal_players": 2,
        "maximal_players": 16,
        "score_index": {
            "KILLS": 3,
            "DEATHS": -1,
            "CAPTURES": 20,
            "FLAG_CAPTURES": 15,
            "FLAG_PICKUPS": 2.5,
            "ASSISTS": 1.5,
            "TEAM_KILLS": -5,
            "TARGET_KILLS": 10
        },
        "teams": [
            {
                "name": "Team Red",
                "arena_color": "RED"
            },
            {
                "name": "$variable2", #
            }
        ]
    }
}
</pre>