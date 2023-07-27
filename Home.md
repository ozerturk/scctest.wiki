	@SuppressWarnings({ "rawtypes" })
	@Override
	public List<?> findByDTOType(ExportKey key, ExportRequest request) throws AODBException {

		log.debug("Entering findByDTOType(key={}, exportRequest={})", key, request);

		Predicate predicate = createPredicated(request);

		IMap<Long, LegDTO> map = hzInstance.getMap("legs");

		Collection<LegDTO> legs = map.values(predicate);

		ArrayList<LegDTO> legList = new ArrayList<>(legs);

		Collections.sort(legList, ascendingComparator);

		if (key.equals(ExportKey.LEG)) {
			return legList;
		} else if (key.equals(ExportKey.FUEL)) {
			return findLegFuels(legList);
		} else if (key.equals(ExportKey.PAX)) {
			return findLegPassengers(legList);
		} else if (key.equals(ExportKey.PLANNED_FUEL)) {
			return findLegPlannedFuels(legList);
		} else if (key.equals(ExportKey.PURELEG)) {
			return legList;
		} else {
			throw new AODBException(AODBError.INVALID_ATTEMPT);
		}
	}