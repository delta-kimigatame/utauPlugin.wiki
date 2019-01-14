# 使い方
## 使い方

```CSharp
using utauPlugin;

namespace sample1
{
    class Program
    {
        static void Main(string[] args)
        {
            UtauPlugin utauPlugin = new UtauPlugin(args[0]);
            utauPlugin.Input();
            //
            //具体的な処理
            //
            utauPlugin.Output();
        }
    }
}
```

## UTAU界隈おなじみの半音上げプラグイン(コンソール)
```CSharp
using utauPlugin;

namespace sample1
{
    class Program
    {
        static void Main(string[] args)
        {
            UtauPlugin utauPlugin = new UtauPlugin(args[0]);
            utauPlugin.Input();
            foreach(Note note in utauPlugin.note)
            {
                note.SetNoteNum(note.GetNoteNum() + 1);
            }
            utauPlugin.Output();
        }
    }
}
```

## 半音上げるプラグイン(WPF版)
MainWindow.xaml
``` Xml
<Window x:Class="noteNumUp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:noteNumUp"
        mc:Ignorable="d"
        Title="MainWindow" Height="350" Width="525">
    <Grid>
        <Button x:Name="button" Content="半音上げる" HorizontalAlignment="Left" Height="115" Margin="97,105,0,0" VerticalAlignment="Top" Width="305" Click="button_Click"/>

    </Grid>
</Window>
```
MainWindow.xaml.cs
```CSharp
using System;
using System.Windows;
using utauPlugin;

namespace noteNumUp
{
    /// <summary>
    /// MainWindow.xaml の相互作用ロジック
    /// </summary>
    public partial class MainWindow : Window
    {
        private UtauPlugin utauPlugin;
        string[] args = Environment.GetCommandLineArgs();
        public MainWindow()
        {
            InitializeComponent();
            utauPlugin = new UtauPlugin(args[1]);
            utauPlugin.Input();
        }

        private void button_Click(object sender, RoutedEventArgs e)
        {
            foreach(Note note in utauPlugin.note)
            {
                note.SetNoteNum(note.GetNoteNum() + 1);
            }
            utauPlugin.Output();
            Close();
        }
    }
}

```


## 原音設定値を活用するサンプル
```CSharp
using utauPlugin;

namespace AddOverlap
{
    class AddOverlap
    {
        static void Main(string[] args)
        {
            UtauPlugin utauPlugin = new UtauPlugin(args[0]);
            utauPlugin.Input();
            utauPlugin.InputVoiceBank();//oto.iniとprefix.mapの読込
            utauPlugin.InitAtParam();//@つきの5パラメータをいい感じに計算
            foreach (Note note in utauPlugin.note)
            {
                note.SetPre(note.GetAtPre());
                note.SetOve(note.GetAtPre());
            }
            utauPlugin.Output();
        }
    }
}
```