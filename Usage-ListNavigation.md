使用 ListNavigation

	final String[] navs={"首页","游戏","壁纸","资讯"};
	this.getCustomActionBar().setListNavigationCallbacks(navs, new OnNavigationListener(){
	
		@Override
		public boolean onNavigationItemSelected(int itemPosition,
				long itemId) {
			showToast("Navigation "+navs[itemPosition]);
			getCustomActionBar().setTitle(navs[itemPosition]);
			return true;
		}
	});

清除ListNavigation  

	this.getCustomActionBar().clearListNavigation();