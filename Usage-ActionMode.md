	this.startCustomActionMode(new ActionMode.Callback(){
	
		@Override
		public void onCreateActionMode(ActionMode mode,
				ActionMenu actionMenu) {
			
		}
		
		@Override
		public boolean onActionItemClicked(ActionMode mode,
				ActionMenuItem menuItem) {
			return false;
		}
		
		@Override
		public void onDestroyActionMode(ActionMode mode) {
			
		}
		
	});