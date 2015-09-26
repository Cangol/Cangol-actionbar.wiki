
#ActionMenu的使用
--
new ActionMenuItem(int id,int text,int drawable,int show)；还重载了其他方法，具体请看其构造方法  
id:唯一标示  
text：文本   
drawable：图片id  
show：1始终显示，0或其他在more菜单中显示

	@Override
	public void onMenuActionCreated(ActionMenu actionMenu) {
		super.onMenuActionCreated(actionMenu);
		//添加menu
		actionMenu.add(new ActionMenuItem(1,R.string.action_delete,-1,1));
		actionMenu.add(new ActionMenuItem(2,R.string.action_selectAll,R.drawable.ic_action_select,1));
		actionMenu.add(new ActionMenuItem(3,R.string.action_invert,R.drawable.ic_action_unselect,0));
	}
	@Override
	public boolean onMenuActionSelected(ActioMenuItem action) {
		//处理事件响应
		switch(action.getId()){
			case 1:
				Toast.makeText(this, R.string.action_delete, Toast.LENGTH_SHORT).show();
				break;
			case 2:
				Toast.makeText(this, R.string.action_selectAll, Toast.LENGTH_SHORT).show();
				break;
			case 3:
				Toast.makeText(this, R.string.action_invert, Toast.LENGTH_SHORT).show();
				break;
		}
		return super.onMenuActionSelected(action);
	}