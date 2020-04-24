Hi Choy, all,

I am afraid we cannot close this case yet. I believe that the movement and the intensity are related to the centre of the tropical cyclone.
### Why I think so:
* In the Table A6-1A, there is missing footnote 21. Therefore they can occur only once in the SIGMET, but there can be more than one CB.
> 21. In the case of cumulonimbus clouds associated with a tropical cyclone covering more than one area within the FIR, these elements can be repeated as necessary. Each location and forecast position must be preceded by an observed or forecast time.
* In the TC ADVISORY, the movement group was presented in TC ADVISORY before CB group was added (in the previous amendment). Therefore it has to be related to the position of the centre, which was the only one available location. Also, CB group can be repeated opposite to teh movement group. So if the movment was related to CB then also movement would be repeated. The TC SIGMET warning is usually based on TC ADVISORY.
### Where I see a problem:
My opinion is that the movement and intensity can be reported on CB currently and not on tc centre. Let see the simplified example:
```XML <iwxxm:TropicalCycloneSIGMET>
    <iwxxm:issueTime/>
    <iwxxm:issuingAirTrafficServicesUnit/>
    <iwxxm:originatingMeteorologicalWatchOffice/>
    <iwxxm:issuingAirTrafficServicesRegion/>
    <iwxxm:sequenceNumber/>
    <iwxxm:validPeriod/>
    <iwxxm:phenomenon/>
    <iwxxm:analysis>
        <iwxxm:TropicalCycloneSIGMETEvolvingConditionCollection tropicalCycloneId="uuid.c529d539-2fa9-428d-937a-867e50056f16">
            <iwxxm:phenomenonTime/>
            <iwxxm:member>
                <iwxxm:SIGMETEvolvingCondition>
                    <iwxxm:geometry>
                        <aixm:AirspaceVolume>
                            <aixm:upperLimit/>
                            <aixm:upperLimitReference/>
                            <aixm:horizontalProjection/>
                        </aixm:AirspaceVolume>
                    </iwxxm:geometry>
                    <iwxxm:directionOfMotion/>
                    <iwxxm:speedOfMotion/>
                </iwxxm:SIGMETEvolvingCondition>
            </iwxxm:member>
            <iwxxm:tropicalCyclonePosition/>
        </iwxxm:TropicalCycloneSIGMETEvolvingConditionCollection>
    </iwxxm:analysis>
    <iwxxm:tropicalCyclone>
        <metce:TropicalCyclone gml:id="uuid.c529d539-2fa9-428d-937a-867e50056f16">
            <metce:name>Gloria</metce:name>
        </metce:TropicalCyclone>
    </iwxxm:tropicalCyclone>
</iwxxm:TropicalCycloneSIGMET>
```
If we need to report several CBs, where should be movment reported?
### Proposals
* The workaround is to report the same movement and intensity on all SIGMETEvolvingCondition elements. Of course, it can be confusing, therefore I think we should fix it in next release. This should be mentioned in TAC-to-XML-Guidance.txt.
* The next release fix should move movement and intensity to <iwxxm:tropicalCyclonePosition/>
```XML
<iwxxm:TropicalCycloneSIGMET>
	<iwxxm:issueTime/>
	<iwxxm:issuingAirTrafficServicesUnit/>
	<iwxxm:originatingMeteorologicalWatchOffice/>
	<iwxxm:issuingAirTrafficServicesRegion/>
	<iwxxm:sequenceNumber/>
	<iwxxm:validPeriod/>
	<iwxxm:phenomenon/>
	<iwxxm:analysis>
		<iwxxm:TropicalCycloneSIGMETEvolvingConditionCollection tropicalCycloneId="uuid.c529d539-2fa9-428d-937a-867e50056f16">
			<iwxxm:phenomenonTime/>
			<iwxxm:member>
				<iwxxm:SIGMETEvolvingCondition >
					<iwxxm:geometry>
						<aixm:AirspaceVolume>
							<aixm:upperLimit/>
							<aixm:upperLimitReference/>
							<aixm:horizontalProjection/>
						</aixm:AirspaceVolume>
					</iwxxm:geometry>
				</iwxxm:SIGMETEvolvingCondition>
			</iwxxm:member>
			<iwxxm:tropicalCyclonePosition intensityChange="WEAKEN">
				<iwxxm:directionOfMotion/>
				<iwxxm:speedOfMotion/>
			</iwxxm:tropicalCyclonePosition>
		</iwxxm:TropicalCycloneSIGMETEvolvingConditionCollection>
	</iwxxm:analysis>
	<iwxxm:tropicalCyclone>
		<metce:TropicalCyclone gml:id="uuid.c529d539-2fa9-428d-937a-867e50056f16">
			<metce:name>Gloria</metce:name>
		</metce:TropicalCyclone>
	</iwxxm:tropicalCyclone>
</iwxxm:TropicalCycloneSIGMET>
```
Of course, all of this is based on the assumption that the movement and intensity are related to the TC centre. If they are not, then the footnote 21 has to be added to movement and intensity in the next amendment.
Any comment welcome.
Jan
