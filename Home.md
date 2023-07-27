	<hz:hazelcast id="hazelcastInstance">
		<hz:config>
			<hz:group name="AODB_HZGroup" password="password123" />
			<hz:management-center enabled="true" url="http://localhost:8088/mancenter" update-interval="10"/>
			<hz:properties>
				<hz:property name="hazelcast.merge.first.run.delay.seconds">300</hz:property>
				<hz:property name="hazelcast.merge.next.run.delay.seconds">120</hz:property>
				<hz:property name="hazelcast.logging.type">slf4j</hz:property>
				<!-- <hz:property name="hazelcast.rest.enabled">true</hz:property> -->
			</hz:properties>
			<hz:network port="${hazelcast.port}" port-auto-increment="true">
				<hz:join>
					<hz:multicast enabled="false" multicast-group="224.2.2.3" multicast-port="54327" />
						<hz:tcp-ip enabled="true">
							<hz:members>${hazelcast.servers}</hz:members>
						</hz:tcp-ip>
				</hz:join>
			</hz:network>
			<hz:map name="legs"
				backup-count="2"
	            read-backup-data="true"
	            max-size="50000"
	            max-size-policy="PER_NODE"
	            eviction-policy="LRU"
	            time-to-live-seconds = "346000">
	            <hz:indexes>
					<hz:index ordered="true" attribute="flightNumber"></hz:index>
					<hz:index ordered="true" attribute="scheduledLocalDepartureDate"></hz:index>
					<hz:index ordered="true" attribute="scheduledDepartureAirport"></hz:index>
					<hz:index ordered="true" attribute="scheduledArrivalAirport"></hz:index>
				</hz:indexes>
	            <hz:merge-policy>com.hazelcast.map.merge.LatestUpdateMapMergePolicy</hz:merge-policy>
	         </hz:map>
	         <hz:map name="flights" time-to-live-seconds="100000" />
		</hz:config>
	</hz:hazelcast>