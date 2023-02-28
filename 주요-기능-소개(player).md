## :triangular_flag_on_post: player
#### :heavy_check_mark: player character
* 움직이는 기능
* 벽 충돌 감지 기능
* 씨앗 먹는 기능



#### :computer: code

<details markdown="1">
<summary>player.java</summary>

```java
package projectFinish;

import javax.swing.ImageIcon;
import javax.swing.JLabel;

public class Player extends JLabel {

	// player 좌표
	private int x;
	private int y;

	// player 이미지
	private ImageIcon playerR;
	private ImageIcon playerL;
	private ImageIcon playerU;
	private ImageIcon playerD;

	// player 방향 상태
	private boolean left;
	private boolean right;
	private boolean up;
	private boolean down;
	// 무적 상태
	private boolean ghost;

	// player 속도 상태
	private final int SPEED = 5;

	// 벽 충돌 상태
	private boolean leftWallCrash;
	private boolean rightWallCrash;
	private boolean topWallCrash;
	private boolean bottomWallCrash;

	PacManFrame mContext;
	private ImageIcon dieMotion;
	private boolean eatItem;

	// player가 보는 방향
	PlayerWay pWay;

	// player 죽은 상태
	private boolean die;

	// player 라이프 상태
	private int lifeCount;

	public Player(PacManFrame mContext) {
		this.mContext = mContext;
		initData();
		setInitLayout();
	}

	public ImageIcon getDieMotion() {
		return dieMotion;
	}

	public void setDieMotion(ImageIcon dieMotion) {
		this.dieMotion = dieMotion;
	}

	public boolean isEatItem() {
		return eatItem;
	}

	public void setEatItem(boolean eatItem) {
		this.eatItem = eatItem;
	}

	public PacManFrame getmContext() {
		return mContext;
	}

	public void setmContext(PacManFrame mContext) {
		this.mContext = mContext;
	}

	public boolean isDie() {
		return die;
	}

	public void setDie(boolean die) {
		this.die = die;
	}

	public int getLifeCount() {
		return lifeCount;
	}

	public void setLifeCount(int lifeCount) {
		this.lifeCount = lifeCount;
	}

	public boolean isGhost() {
		return ghost;
	}

	public void setGhost(boolean ghost) {
		this.ghost = ghost;
	}

	public PlayerWay getpWay() {
		return pWay;
	}

	public boolean isLeftWallCrash() {
		return leftWallCrash;
	}

	public void setLeftWallCrash(boolean leftWallCrash) {
		this.leftWallCrash = leftWallCrash;
	}

	public boolean isRightWallCrash() {
		return rightWallCrash;
	}

	public void setRightWallCrash(boolean rightWallCrash) {
		this.rightWallCrash = rightWallCrash;
	}

	public boolean isTopWallCrash() {
		return topWallCrash;
	}

	public void setTopWallCrash(boolean topWallCrash) {
		this.topWallCrash = topWallCrash;
	}

	public boolean isBottomWallCrash() {
		return bottomWallCrash;
	}

	public void setBottomWallCrash(boolean bottomWallCrash) {
		this.bottomWallCrash = bottomWallCrash;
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

	public boolean isLeft() {
		return left;
	}

	public void setLeft(boolean left) {
		this.left = left;
	}

	public boolean isRight() {
		return right;
	}

	public void setRight(boolean right) {
		this.right = right;
	}

	public boolean isUp() {
		return up;
	}

	public void setUp(boolean up) {
		this.up = up;
	}

	public boolean isDown() {
		return down;
	}

	public void setDown(boolean down) {
		this.down = down;
	}

	private void initData() {
		playerR = new ImageIcon("images/PacmanR.png");
		playerL = new ImageIcon("images/PacmanL.png");
		playerU = new ImageIcon("images/PacmanU.png");
		playerD = new ImageIcon("images/PacmanD.png");
		dieMotion = new ImageIcon("images/die.gif");
		left = false;
		right = false;
		up = false;
		down = false;
		leftWallCrash = false;
		rightWallCrash = false;
		topWallCrash = false;
		bottomWallCrash = false;
		pWay = PlayerWay.RIGHT;
		die = false;
		lifeCount = 3;
		eatItem = false;
	}

	private void setInitLayout() {
		x = 340;
		y = 350;
		setSize(40, 40);
		setLocation(x, y);
		setIcon(playerR);
	}

	public void initThread() {
		new Thread(new Runnable() {
			@Override
			public void run() {
				if (left) {
					left();
				} else if (right) {
					right();
				} else if (up) {
					up();
				} else if (down) {
					down();
				}
			}
		}).start();
	}

	public void left() {
		pWay = PlayerWay.LEFT;
		setIcon(playerL);
		while (left) {
			x = x - SPEED;
			setLocation(x, y);
			eatSeed();
			eatItem();
			try {
				Thread.sleep(15);
			} catch (InterruptedException e) {
				e.printStackTrace();
			}
		}
	}

	public void right() {
		pWay = PlayerWay.RIGHT;
		setIcon(playerR);
		while (right) {
			x = x + SPEED;
			setLocation(x, y);
			eatSeed();
			eatItem();
			try {
				Thread.sleep(15);
			} catch (InterruptedException e) {
				e.printStackTrace();
			}
		}
	}

	public void up() {
		pWay = PlayerWay.UP;
		setIcon(playerU);
		while (up) {
			y = y - SPEED;
			setLocation(x, y);
			eatSeed();
			eatItem();
			try {
				Thread.sleep(15);
			} catch (InterruptedException e) {
				e.printStackTrace();
			}
		}
	}

	public void down() {
		pWay = PlayerWay.DOWN;
		setIcon(playerD);
		while (down) {
			y = y + SPEED;
			setLocation(x, y);
			eatSeed();
			eatItem();
			try {
				Thread.sleep(15);
			} catch (InterruptedException e) {
				e.printStackTrace();
			}
		}
	}

	public void resurrection() {
		this.x = 340;
		this.y = 340;
		setLocation(340, 340);
		setIcon(playerR);
		ghost = false;
		repaint();
	}

	public void eatSeed() {
		if (left) {
			for (int i = 0; i < mContext.getSeed().length; i++) {
				if (Math.abs(x - mContext.getSeed(i).getX()) < 15 && Math.abs(y - mContext.getSeed(i).getY()) < 15) {
					mContext.getSeed(i).setIcon(null);
					mContext.getScore().scoreUp();
					mContext.getSeed(i).setLocation(0, 0);
				}
			}
			mContext.repaint();
		} // end of isLeft

		if (right) {
			for (int i = 0; i < mContext.getSeed().length; i++) {
				if (Math.abs(x - mContext.getSeed(i).getX()) < 15 && Math.abs(y - mContext.getSeed(i).getY()) < 15) {
					mContext.getSeed(i).setIcon(null);
					mContext.getScore().scoreUp();
					mContext.getSeed(i).setLocation(0, 0);
				}
			}
			mContext.repaint();
		} // end of isRight

		if (up) {
			for (int i = 0; i < mContext.getSeed().length; i++) {
				if (Math.abs(x - mContext.getSeed(i).getX()) < 15 && Math.abs(y - mContext.getSeed(i).getY()) < 15) {
					mContext.getSeed(i).setIcon(null);
					mContext.getScore().scoreUp();
					mContext.getSeed(i).setLocation(0, 0);
				}
			}
			mContext.repaint();
		} // end of isUp

		if (down) {
			for (int i = 0; i < mContext.getSeed().length; i++) {
				if (Math.abs(x - mContext.getSeed(i).getX()) < 15 && Math.abs(y - mContext.getSeed(i).getY()) < 15) {
					mContext.getSeed(i).setIcon(null);
					mContext.getScore().scoreUp();
					mContext.getSeed(i).setLocation(0, 0);
				}
			}
			mContext.repaint();
		} // end of isDown
	}// end of eatSeed

	// 구슬 먹은 경우
	public void eatItem() {
		if (up) {
			for (int i = 0; i < mContext.getItemList().size(); i++) {
				if (Math.abs(x - mContext.getItem(i).getX()) < 15
						&& Math.abs(y - mContext.getItem(i).getY()) < 15) {
					mContext.getItem(i).setIcon(null);
					mContext.remove(mContext.getItem(i));
					eatItem = true;
					mContext.getItem(i).setX(0);
					mContext.getItem(i).setY(0);
				}
			}
			mContext.repaint();
		} // end of isUp

		if (down) {
			for (int i = 0; i < mContext.getItemList().size(); i++) {
				if (Math.abs(x - mContext.getItem(i).getX()) < 15
						&& Math.abs(y - mContext.getItem(i).getY()) < 15) {
					mContext.getItem(i).setIcon(null);
					mContext.remove(mContext.getItem(i));
					eatItem = true;
					mContext.getItem(i).setX(0);
					mContext.getItem(i).setY(0);
				}
			}
			mContext.repaint();
		} // end of isDown
	}

} // end of class
```
</details>

<details markdown="1">
<summary>backgroundPlayerService.java</summary>

```java
package projectFinish;

import java.awt.Color;

import java.awt.image.BufferedImage;
import java.io.File;
import java.io.IOException;

import javax.imageio.ImageIO;

public class BackgroundPlayerService implements Runnable {

	private Player player;
	private BufferedImage image;
	private PacManFrame mContext;

	public BackgroundPlayerService(Player player, PacManFrame mContext) {
		this.player = player;
		this.mContext = mContext;
		try {
			image = ImageIO.read(new File("images/backgroundMapService.png"));
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

	@Override
	public void run() {
		while (true) {
			// 왼쪽 충돌 감지 좌표
			Color leftColor = new Color(image.getRGB(player.getX() - 7, player.getY() + 5));
			Color leftColorX = new Color(image.getRGB(player.getX() - 8, player.getY() + 40));
			// 오른쪽 충돌 감지 좌표
			Color rightColor = new Color(image.getRGB(player.getX() + 42, player.getY() + 45));
			Color rightColorX = new Color(image.getRGB(player.getX() + 45, player.getY() + 10));
			// 위 충돌 감지 좌표
			Color topColor = new Color(image.getRGB(player.getX(), player.getY()));
			Color topColorX = new Color(image.getRGB(player.getX() + 40, player.getY()));
			// 아래 충돌 감지 좌표
			Color bottomColor = new Color(image.getRGB(player.getX() - 3, player.getY() + 50));
			Color bottomColorX = new Color(image.getRGB((player.getX() + 40), (player.getY() + 50)));

			if (((rightColor.getRed() == 255 && rightColor.getGreen() == 0 && rightColor.getBlue() == 0)
					&& player.getpWay() == PlayerWay.RIGHT)
					|| ((rightColorX.getRed() == 255 && rightColorX.getGreen() == 0 && rightColorX.getBlue() == 0)
							&& player.getpWay() == PlayerWay.RIGHT)) {
				player.setRight(false);
				player.setRightWallCrash(true);
			} else if ((leftColor.getRed() == 255 && leftColor.getGreen() == 0 && leftColor.getBlue() == 0
					&& player.getpWay() == PlayerWay.LEFT)
					|| ((leftColorX.getRed() == 255 && leftColorX.getGreen() == 0 && leftColorX.getBlue() == 0)
							&& player.getpWay() == PlayerWay.LEFT)) {
				player.setLeft(false);
				player.setLeftWallCrash(true);
			} else if ((topColor.getRed() == 255 && topColor.getGreen() == 0 && topColor.getBlue() == 0
					&& player.getpWay() == PlayerWay.UP)
					|| ((topColorX.getRed() == 255 && topColorX.getGreen() == 0 && topColorX.getBlue() == 0)
							&& player.getpWay() == PlayerWay.UP)) {
				player.setUp(false);
				player.setTopWallCrash(true);
			} else if ((bottomColor.getRed() == 255 && bottomColor.getGreen() == 0 && bottomColor.getBlue() == 0
					&& player.getpWay() == PlayerWay.DOWN)
					|| ((bottomColorX.getRed() == 255 && bottomColorX.getGreen() == 0 && bottomColorX.getBlue() == 0)
							&& player.getpWay() == PlayerWay.DOWN)) {
				player.setDown(false);
				player.setBottomWallCrash(true);
			} else {
				player.setRightWallCrash(false);
				player.setLeftWallCrash(false);
				player.setTopWallCrash(false);
				player.setBottomWallCrash(false);
			}
			
			// 게임 정상 종료
			if (mContext.getScoreN() == 5950) {
				mContext.getGameBGM().getClip().loop(0);
				mContext.getGameBGM().getGainControl().setValue(-80.0f);
				new GameSuccessFrame();
				mContext.setVisible(false);
				break;
			}

			try {
				Thread.sleep(3);
			} catch (InterruptedException e) {
				e.printStackTrace();
			}

		}
	}

} // end of class
```
</details>
