		private Predicate createPredicated(ExportRequest request) {
		Predicate predicate = new SqlPredicate("legType NOT IN ('I','N','Y','Z') AND counter=0 AND flightCarrier='TK' AND legState NOT IN ('CNL','RTR','DEL') ");

		Predicate predicateBeginDepDt = null;
		Predicate predicateEndDepDt = null;

		if (request.getScheduledDepartureBeginDate() != null) {
			predicateBeginDepDt = Predicates.greaterEqual("scheduledDepartureDt", TimeHelper.parse2TimestampWithLegDateTime(request.getScheduledDepartureBeginDate()));
			predicateEndDepDt = Predicates.lessEqual("scheduledDepartureDt", TimeHelper.parse2TimestampWithLegDateTime(request.getScheduledDepartureEndDate()));
		}
		
		if (request.getEstimatedDepartureBeginDate() != null) {
			predicateBeginDepDt = Predicates.greaterEqual("estimatedDepartureDt", TimeHelper.parse2TimestampWithLegDateTime(request.getEstimatedDepartureBeginDate()));
			predicateEndDepDt   = Predicates.lessEqual("estimatedDepartureDt", TimeHelper.parse2TimestampWithLegDateTime(request.getEstimatedDepartureEndDate()));
		}

		Predicate predicateSchedDepAp = Predicates.equal("scheduledDepartureAirport", request.getScheduledDepartureAirport());
		Predicate predicateSchedArrAp = Predicates.equal("scheduledArrivalAirport", request.getScheduledArrivalAirport());

		Predicate predicateTruncSchedDepDate = Predicates.equal("scheduledDepartureDate", request.getScheduledDepartureDate());
		Predicate predicateTruncSchedLocalDepDate = Predicates.equal("scheduledLocalDepartureDate", request.getScheduledDepartureLocalDate());
		Predicate predicateDayOfOriginDt = Predicates.equal("dayOfOrigin", request.getDayOfOrigin());
		Predicate predicateFlightNumber = Predicates.equal("flightNumber", request.getFlightNumber());


		if (StringUtils.isNotEmpty(request.getScheduledDepartureBeginDate()) || StringUtils.isNotEmpty(request.getEstimatedDepartureBeginDate())) {
			predicate = Predicates.and(predicate, predicateBeginDepDt);
			predicate = Predicates.and(predicate, predicateEndDepDt);
		}
		if (StringUtils.isNotEmpty(request.getScheduledDepartureAirport())) {
			predicate = Predicates.and(predicate, predicateSchedDepAp);
		}
		if (StringUtils.isNotEmpty(request.getScheduledArrivalAirport())) {
			predicate = Predicates.and(predicate, predicateSchedArrAp);
		}

		if (StringUtils.isNotEmpty(request.getScheduledDepartureLocalDate())) {
			predicate = Predicates.and(predicate, predicateTruncSchedLocalDepDate);
		}

		if (StringUtils.isNotEmpty(request.getScheduledDepartureDate())) {
			predicate = Predicates.and(predicate, predicateTruncSchedDepDate);
		}
		
		if (StringUtils.isNotEmpty(request.getDayOfOrigin())) {
			predicate = Predicates.and(predicate, predicateDayOfOriginDt);
		}

		if (0L != request.getFlightNumber()) {
			predicate = Predicates.and(predicate, predicateFlightNumber);
		}
		return predicate;
	}