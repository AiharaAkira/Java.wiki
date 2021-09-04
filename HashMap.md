# WordDictionary

## WordDictionary
```
import java.util.HashMap;

public class WordDictionary {

	HashMap<String, String> word = new HashMap<String, String>();

	public void addWord(String english, String korean) {
		word.put(english, korean);
	}

	public String find(String english) {
		for(String key : word.keySet()) {
			if(key.toLowerCase().equals(english.toLowerCase())) {
				return word.get(key);
			}
			
			
		}
		return null;
		
		
	}

}


```

## Main
```
public class Main {
    public static void main(String[] args) {
        WordDictionary dictionary = new WordDictionary();
        dictionary.addWord("Movie", "영화");
        dictionary.addWord("cat", "고양이");
        dictionary.addWord("Dog", "개");
        dictionary.addWord("book", "책");
        dictionary.addWord("soap", "비누");
        dictionary.addWord("Glasses", "안경");

        System.out.println(dictionary.find("Book"));
        System.out.println(dictionary.find("glasses"));
    }
}

```

## console
```
책
안경
```
## 해설

> 해쉬맵을 사용하여 저장되어 있는 단어의 뜻을 불러오는 프로젝트이다.(이때, 저장되어있지 않은 단어는 null값을 리턴하도록 설정)

> 단어를 저장하기 위해서 해쉬맵을 생성한 후, 그 Key에 따라서 value를 찾아가게 find메소드를 만들었다.

> 이후에 Main class에서 인스턴스를 생성 후 테스트를 진행해 보았다.