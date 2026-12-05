# Ex.No: 10  Implementation of 2D/3D game 
### DATE: 05.12.2026                                                                          
### REGISTER NUMBER : 212225040118

## AIM:
To develop a 2D game using C# program in Unity.

## ALGORITHM:
# STEP 1: 
Create a 2D project in Unity.

# STEP 2: 
Add player, hurdles, coins, track in the frame and add the valid collider2D component.

# STEP 3: 
Click Assets -> Create -> # Script.

# STEP 4: 
Create player.cs and coinmanger.cs script and add C# code.

# STEP 5: 
Click canvas -> Gamemanager -> add Score and value.

# STEP 6: 
Drag the script to player and coin.

# STEP 7: 
Run the scene and display the output.
## PROGRAM:

### Player.cs:
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Player : MonoBehaviour
{
    public float speed, jumpforce;
    private Rigidbody2D rb;
    public Score cc;
    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    // Update is called once per frame
    void Update()
    {
        float moveinp = Input.GetAxis("Horizontal");
        transform.position += new Vector3(moveinp , 0, 0) * speed * Time.deltaTime;
        if (Input.GetKeyDown(KeyCode.Space) && Mathf.Abs(rb.velocity.y) < 0.001f)
        {
            rb.AddForce(new Vector2(0, jumpforce), ForceMode2D.Impulse);
        }

    }
    
    private void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Destroy"))
        {
            cc.coincount++;
            Destroy(other.gameObject);
        }

    }
}

```

### Score.cs:

```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class Score : MonoBehaviour
{
    // Start is called before the first frame update
    public int coincount;
    public Text value;
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        value.text = coincount.ToString();
        
    }
}

```

### Output:
<img width="1611" height="967" alt="image" src="https://github.com/user-attachments/assets/81b77410-86c4-428d-80b0-c5199c4fe96d" />
<img width="1610" height="915" alt="image" src="https://github.com/user-attachments/assets/a1019011-e116-45f6-8f86-32ebd5423336" />


### Result:
Thus the game was developed using Unity and adopted AI technology.
