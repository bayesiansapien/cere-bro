---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.37769
url: https://huggingface.co/papers/2612.37769
arxiv_url: https://arxiv.org/abs/2612.37769
date: 2026-12-24
---

# Who Is on the Pitch Matters: Skill-Aware Intention Forecasting from Broadcast Tracking in Soccer

Most models that forecast what a soccer player will do with the ball treat the players as interchangeable: two players in the same spot get the same forecast, whoever they are. Most of the few that take identity into account do it through a player ID. An ID adds one dimension per player, so it needs a lot of data for every one of them and overfits when a season or two is all there is; it also says nothing about a player the model has not seen. We model the players as individual agents instead, each described by what he usually does and how well: a few statistics and ratings from his club seasons before the tournament. We test this on broadcast tracking of the 2022 FIFA World Cup. At every action on the ball we forecast the type of action, and for a pass the intended receiver, the height and the end point; for a carry, its end point. First, the network reads the scene: where every player is and how he moves, but not who he is. Then the descriptors are added, and each forecast gets its own set of them. In cross-validation over 44 matches and on ten held-out test matches, the descriptors improve the forecast of the action and of the receiver, and both improve even for players the model never saw in training. Broadcast tracking needs one more step: the provider's estimates of players outside the camera view use later frames. We replace them with an honest state, each unseen player standing where he was last seen, which recovers about two fifths of the leaked gain. Finally, a professional analyst judged every action in the 90 minutes of the World Cup final; where he would have chosen another action, the model is less sure of the player's choice too. The code is at https://github.com/andreyshelopugin/WhoIsOnThePitch.
