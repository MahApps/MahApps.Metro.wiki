code as follow:
MetroTabItem tTabItem = new MetroTabItem();
tTabItem.Header = "test";
tTabItem.CloseButtonEnabled = true;
tabCtrl.Items.Add(tTabItem);

when I close the tab item on UI, it caused pagefault.

thanks.