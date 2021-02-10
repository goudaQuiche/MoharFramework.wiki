# Purpose
In the example I worked on, it triggers a thought when a foot is missing.

My example checks if a foot is missing. It should work for any hediff(missingBodyPart is a hediff). There is a lifeStage filter, and you can ignore or not the thought if another hediff is present on the same limb(in my case, it was bionic leg/bionic foot/peg leg/prosthetic leg/...). It's like a blacklist/whitelist for the thought, but I chose to make the field more talkative.

# Example
https://github.com/goudaQuiche/MoHARHediffsExamples/blob/master/Defs/ThoughtDefs/missingFootSadness.xml

# Fields
* `<race>MyRace<race>` filters the thought for a specific race
* `<hediff>MissingBodyPart</hediff>` the hediff that we check to maybe trigger the thought
* `<ignoreThoughtIfAddedPart>true</ignoreThoughtIfAddedPart>` if any added part is detected on the limb, the thought will be ignored

* `<applyThoughtHediffList>` Even if an added part of this type is met, the thought will still be applied

```
<applyThoughtHediffList>
            <li>WoodenFoot</li>
            <li>PegLeg</li>
            <li>SimpleProstheticLeg</li>
</applyThoughtHediffList>
```

* `<ignoreThoughtHediffList>` The thought wont trigger if the limb has this hediff
```
        <ignoreThoughtHediffList>
            <li>BionicLeg</li>
            <li>ArchotechLeg</li>
        </ignoreThoughtHediffList>
```

* `<bodyPart>Foot</bodyPart>` The bodypart that we check. Note that you can also use `bodyPartLabel` for a more specific limb
* `<bpNum>2</bpNum>` the number of bodypart affected by the hediff for us to trigger the thought
* `<lifeStages>` The thought will only be triggered if the pawn has his lifeStage included in this list
```
<lifeStages>
            <li>HumanlikeAdult</li>
            <li>HumanlikeMature</li>
            <li>HumanlikeOld</li>
        </lifeStages>
```

Note that `ignoreThoughtIfAddedPart` and the Black/White list system are exclusive and dont work together