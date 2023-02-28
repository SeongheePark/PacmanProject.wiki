## 🚩 Start | Finish Frame
#### ✔️ 시작과 종료 화면 frame
* 시작 화면에서 버튼으로 게임 시작 가능
* 성공 여부에 따라 종료 화면 따로 제작

#### 💻 code

<details markdown="1">
<summary>GameStartFrame.java</summary>

```java
package projectFinish;

import java.awt.Color;
import java.awt.Font;
import java.awt.Graphics;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;

public class GameStartFrame extends JFrame implements ActionListener {
	private JLabel startMap;
	private JButton startButton;
	private BGM bgm;

	public GameStartFrame() {
		initData();
		setInitLayout();
		addEventListener();
	}

	private void initData() {
		setTitle("Pacman Game");
		setSize(800, 800);
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		startMap = new JLabel(new ImageIcon("images/startMap.jpg"));
		setContentPane(startMap);
		startButton = new JButton("Game Start");
		bgm = new BGM();
	}

	private void setInitLayout() {
		setVisible(true);
		// 게임 시작 버튼 생성
		startMap.add(startButton);
		startButton.setSize(230, 50);
		startButton.setLocation(270, 600);
		startButton.setBorderPainted(false);
		startButton.setBackground(Color.yellow);
	}

	private void addEventListener() {
		startButton.addActionListener(this);
	}

	@Override
	public void actionPerformed(ActionEvent e) {
		bgm.getGainControl().setValue(-80.0f);
		JButton startButton = (JButton) e.getSource();
		new PacManFrame();
		setVisible(false);
	}

	public void paint(Graphics g) {
		super.paint(g);
		Font startFont = new Font("consolas", Font.BOLD, 50);
		g.setFont(startFont);
		g.setColor(Color.white);
		g.drawString("Let's Play!", 250, 590);
		Font projectName = new Font("consolas", Font.BOLD, 15);
		g.setFont(projectName);
		g.setColor(Color.white);
		g.drawString("made by ProjectC", 620, 770);
	}

	public static void main(String[] args) {
		new GameStartFrame();
	}

}
```
</details>
<details markdown="1">
<summary>GameSuccessFrame.java</summary>

```java
package projectFinish;

import java.awt.Color;
import java.awt.Font;
import java.awt.Graphics;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;

public class GameSuccessFrame extends JFrame implements ActionListener {
	private JLabel gameOverMap;
	private JButton startButton;
	private JLabel gameSuccess;

	public GameSuccessFrame() {
		initData();
		setInitLayout(); 
		addEventListener();
	}

	private void initData() {
		setTitle("팩맨");
		setSize(800, 800);
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		gameOverMap = new JLabel(new ImageIcon("images/gameEndMap.jpg"));
		setContentPane(gameOverMap);
		startButton = new JButton("Game Start!");
		gameSuccess = new JLabel(new ImageIcon("images/youWin.png"));
	}

	private void setInitLayout() {
		setVisible(true);
		gameOverMap.add(startButton);
		startButton.setSize(200, 50);
		startButton.setLocation(290, 600);
		startButton.setBorderPainted(false);
		startButton.setBackground(Color.yellow);
		gameSuccess.setSize(800, 200);
		gameSuccess.setLocation(10, 300);
		add(gameSuccess);
	}

	private void addEventListener() { 
		startButton.addActionListener(this);
	}

	@Override
	public void actionPerformed(ActionEvent e) {
		JButton startButton = (JButton) e.getSource();
		new PacManFrame();
		setVisible(false);
	}

	public void paint(Graphics g) {
		super.paint(g);
		Font font1 = new Font("consolas", Font.BOLD, 20);
		g.setFont(font1);
		g.setColor(Color.white);
		g.drawString("Congratulations!", 320, 590);
	}
}
```
</details>
<details markdown="1">
<summary>GameOverFrame.java</summary>

```java
package projectFinish;

import java.awt.Color;
import java.awt.Font;
import java.awt.Graphics;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

import javax.swing.ImageIcon;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;

public class GameOverFrame extends JFrame implements ActionListener {
	private JLabel gameOverMap;
	private JButton startButton;
	private JLabel gameOver;
	private JLabel gameSuccess;

	public GameOverFrame() {
		initData();
		setInitLayout();
		addEventListener();
	}

	private void initData() {
		setTitle("팩맨");
		setSize(800, 800);
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		gameOverMap = new JLabel(new ImageIcon("images/gameEndMap.jpg"));
		setContentPane(gameOverMap);
		startButton = new JButton("Game Start!");
		gameOver = new JLabel(new ImageIcon("images/gameOver.png"));
		gameSuccess = new JLabel(new ImageIcon("images/youWin.png"));
	}

	private void setInitLayout() { 
		setVisible(true);
		gameOverMap.add(startButton);
		startButton.setSize(200, 50);
		startButton.setLocation(290, 600);
		startButton.setBorderPainted(false);
		startButton.setBackground(Color.yellow);
		gameOver.setSize(800, 200);
		gameOver.setLocation(10, 300);
		add(gameOver);
	}

	private void addEventListener() {
		startButton.addActionListener(this);
	}

	@Override
	public void actionPerformed(ActionEvent e) {
		JButton startButton = (JButton) e.getSource();
		new PacManFrame();
		setVisible(false);
	}

	public void paint(Graphics g) {
		super.paint(g);
		Font font = new Font("consolas", Font.BOLD, 20);
		g.setFont(font);
		g.setColor(Color.white);
		g.drawString("Try Again!", 340, 590);
	}
}
```
</details>

#### 📷 View
<details markdown="1">
<summary>startImage</summary>

![](https://user-images.githubusercontent.com/122020520/221758279-37deaa22-7015-4747-a9c1-88a45a0ebb14.png)
</details>

<details markdown="1">
<summary>GameSuccessImage</summary>

![](https://user-images.githubusercontent.com/122020520/221758297-6dd2a48b-a347-4caa-9325-e8d245985d8b.png)
</details>
<details markdown="1">

<summary>GameOverImage</summary>

![](https://user-images.githubusercontent.com/122020520/221758310-33a1de1c-dbe0-4c34-80db-81cb0e479c66.png)
</details>