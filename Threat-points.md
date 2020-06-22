Threat points in RimWorld determine how difficult incidents are, by changing how many enemies can spawn, what tactics they can use and what types of enemies are allowed.

They are calculated as follows:
* When incident fires, wealth for the map/caravan is calculated
* A curve is used to translate the wealth into points
* Added to that is a value per pawn based on a different curve
* This second curve gives each pawn a value which is based on the map wealth (so rich map means each pawn is worth more)
* Points get modified by 70-90% for caravans, 40-200% based on adaption, 70-100% based on days since arrival, 10-220% based on difficulty

Adaption depends on how well the player is doing, reaching 200% after 3 years. Each pawn downed or killed reduces adaption. Before 10 days played points get multiplied by 70%, after 40 days 100%, scaling between 10 and 40 days. Difficulty modifies the points by 10%, 30%, 60%, 100%, 155% or 220% based on which one is being used.

There is a few more factors that get taken into account, but for now they are all unused and thus don't affect the points.