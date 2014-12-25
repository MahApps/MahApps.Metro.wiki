
<Controls:ToggleSwitchButton Command="{Binding Source={StaticResource ResourceKey=ExplorerViewModel}, Path=OpenExplorer}" CommandParameter="{Binding ElementName=LogFileDir, Path=Text}"></Controls:ToggleSwitchButton>

can not trigger Command, but I use checkbox which is ok.