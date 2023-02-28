## 🚩 item | Life
#### ✔️ game item | Life
* enemy를 멈추게 하는 stopwatch item
* game을 진행할 수 있는 생명 3개 부여

#### 💻 code

<details markdown="1">
<summary>Item.java</summary>

```java
package projectFinish;

import javax.swing.ImageIcon;
import javax.swing.JLabel;

public class item extends JLabel{

	private int x = 150;
	private int y = 150;
	private ImageIcon item;

	public item(int x,int y) {
		setInitData(x, y);
		setInitLayout();
	}

	public int getX() {
		return x;
	}

	public void setX(int x) {
		this.x = x;
	}

	public int getY() {
		return y;
	}

	public void setY(int y) {
		this.y = y;
	}
	
	private void setInitData(int x, int y) {
		this.x = x;
		this.y = y;
		item = new ImageIcon("images/stopwatch.png");
	}

	private void setInitLayout() {
		setSize(50, 50);
		setLocation(x, y);
		setIcon(item);
	}
}
```
</details>
<details markdown="1">
<summary>PacmanFrame.java</summary>

```java
public class PacManFrame extends JFrame {
    private JLabel[] life = new JLabel[3];
       for (int i = 0; i < life.length; i++) {
	    life[i] = new JLabel(new ImageIcon("images/life.png"));
	    life[i].setSize(50, 50);
		}
        lifeX = 400;
        lifeY = 715;
	for (int i = 0; i < life.length; i++) {
	    add(life[i]);
	    life[i].setLocation(lifeX, lifeY);
	    lifeX += 50;
		}
```
</details>
