## 🚩 score | seed
#### ✔️ game score | seed
* 씨앗을 먹으면 점수 획득
* map 전체 좌표를 이용해 seed 배열

#### 💻 code

<details markdown="1">
<summary>Score.java</summary>

```java
package projectFinish;

public class Score {
	private int score = 0;

	public int getScore() {
		return score;
	}

	public void setScore(int score) {
		this.score = score;
	}

	public Score() {

	}

	public int scoreUp() {
		this.score += 50;
		return score;
	}
}
```
</details>
<details markdown="1">
<summary>PacmanFrame.java</summary>

```java
// seed 1번 지점 x 6개찍기
		for (int i = 0; i < 6; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedX += 53;
		}
		seedX = 420;
		// seed 6번지점 x 6개찍기
		for (int i = 6; i < 12; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedX += 52;
		}
		seedX = 55;
		seedY = 670;
		// seed 96번지점 x 6개 찍기
		for (int i = 14; i < 20; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedX += 53;
		}
		seedX = 420;
		// seed 101번지점 x 6개찍기
		for (int i = 20; i < 26; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedX += 52;
		}
		seedX = 55;
		seedY = 100;
		// seed 1번 지점 y 11개 찍기
		for (int i = 26; i < 37; i++) {
			// 아이템 부분 씨앗 없애기
			if (i == 28) {
				seedY = 256;
				continue;
			} else if (i == 34) {
				seedY = 568;
				continue;
			}
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 52;
		}
		seedX = 680;
		seedY = 100;
		// seed 10번 지점 y 11개 찍기
		for (int i = 37; i < 48; i++) {
			// 아이템 부분 씨앗 없애기
			if (i == 39) {
				seedY = 256;
				continue;
			} else if (i == 45) {
				seedY = 568;
				continue;
			}
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 52;
		}
		// seed 16번 지점 y 9개 찍기
		seedX = 160;
		seedY = 140;
		for (int i = 48; i < 57; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 53;
		} // seed 17번 지점 y 9개 찍기
		seedX = 215;
		seedY = 140;
		for (int i = 57; i < 66; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 53;
		}
		seedX = 270;
		seedY = 190;
		// seed 25번 지점 x 2개 찍기
		for (int i = 66; i < 68; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedX += 50;
		}
		seedX = 270;
		seedY = 140;
		// seed 17번 지점 x 2개 찍기
		for (int i = 70; i < 72; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedX += 50;
		}
		seedX = 270;
		seedY = 245;
		// seed 33번 지점 x 5개 찍기
		for (int i = 72; i < 77; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedX += 50;
		}
		// seed 19번 지점 x 2개
		seedX = 420;
		seedY = 140;
		for (int i = 77; i < 79; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedX += 50;
		}
		seedX = 420;
		seedY = 190;
		// seed 27번 지점 x 2개
		for (int i = 79; i < 81; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedX += 50;
		}
		seedX = 520;
		seedY = 140;
		// seed 44번 지점 y 9개
		for (int i = 81; i < 90; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 53;
		}
		seedX = 570;
		seedY = 140;
		// seed 45번 지점 y 9개
		for (int i = 90; i < 99; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 53;
		}
		seedX = 270;
		seedY = 350;
		// seed 52번 지점 x 5개
		for (int i = 99; i < 104; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedX += 50;
		}
		seedX = 320;
		seedY = 460;
		// seed 70번 지점 y 4개
		for (int i = 104; i < 108; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 53;
		}
		seedX = 270;
		seedY = 460;
		// seed 69번 지점 y 3개
		for (int i = 108; i < 111; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 53;
		}
		seedX = 420;
		seedY = 460;
		// seed 72번 지점 y 4개
		for (int i = 111; i < 115; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 53;
		}
		seedX = 470;
		seedY = 460;
		// seed 73번 지점 y 3개
		for (int i = 115; i < 118; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 53;
		}
		seedX = 105;
		seedY = 300;
		// seed 41번 지점 y 3개
		for (int i = 118; i < 121; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 50;
		}
		seedX = 625;
		seedY = 300;
		// seed 46번 지점 y 3개
		for (int i = 121; i < 124; i++) {
			add(seed[i]);
			seed[i].setLocation(seedX, seedY);
			seedY += 50;
		}
		// seed 12번 지점
		add(seed[125]);
		seed[125].setLocation(320, 90);
		// seed 13번 지점
		add(seed[126]);
		seed[126].setLocation(420, 90);
		// seed 13번 지점
		add(seed[127]);
		seed[127].setLocation(370, 460);

```
</details>