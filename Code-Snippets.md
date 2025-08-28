## Main Menu ##


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class MainMenu : MonoBehaviour
{
    public void Play()
    {
        GameFlow.score = 50;
        GameFlow.plateNum = 0;
        GameFlow.plateXpos = 1;
        GameFlow.emptyPlateNow = -1;

        for (int i = 0; i < GameFlow.orderTimer.Length; i++)
        {
            GameFlow.orderTimer[i] = 20f;
            GameFlow.orderValue[i] = 0;
            GameFlow.plateValue[i] = 0;
        }

        Time.timeScale = 1f;
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex + 1);
    }

    public void Quit()
    {
        Application.Quit();
        Debug.Log("Player has quit the game");
    }
}


## Pause Menu ##


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class PauseMenu : MonoBehaviour
{
    public bool isGamePaused = false;
    public GameObject PauseMenuCanvas;

    

    private void Update()
    {
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            if (isGamePaused)
            {
                Play();
            }
            else
            {
                Stop();
            }
        }
    }

    void Stop()
    {
        PauseMenuCanvas.SetActive(true);
        Time.timeScale = 0f;
        isGamePaused = true;
    }

    public void Play()
    {
        PauseMenuCanvas.SetActive(false);
        Time.timeScale = 1f;
        isGamePaused = false;
    }

    public void MainMenuButton()
    {
        SceneManager.LoadScene("MainMenu");
    }
}


## Game Over Screen ##


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;

public class GameOver : MonoBehaviour
{
    [SerializeField] private GameObject GameOverCanvas;

    private bool isGameOver = false;

    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        if (isGameOver) return;

        if(GameFlow.score <= 0)
        {
            TriggerGameOver();
        }
    }

    void TriggerGameOver()
    {
        isGameOver = true;
        Time.timeScale = 0f;
        GameOverCanvas.SetActive(true);
        Debug.Log("Game Over!");
    }

    public void RestartGame()
    {
        GameFlow.score = 50;
        GameFlow.plateNum = 0;
        GameFlow.plateXpos = 1;
        GameFlow.emptyPlateNow = -1;

        for (int i = 0; i < GameFlow.orderTimer.Length; i++)
        {
            GameFlow.orderTimer[i] = 20f;
            GameFlow.orderValue[i] = 0;
            GameFlow.plateValue[i] = 0;
        }

        Time.timeScale = 1f;
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
    }

    public void QuitGame()
    {
        SceneManager.LoadScene("MainMenu");
        Debug.Log("Exiting to main menu");
    }
}


## Congratulations screen ##


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;


public class CongratsScript : MonoBehaviour
{
    [SerializeField] private GameObject CongratulationsCanvas;

    private bool hasWon = false;

    // Start is called before the first frame update
    void Start()
    {

    }

    // Update is called once per frame
    void Update()
    {
        if (hasWon) return;

        if (GameFlow.score >= 100)
        {
            TriggerVictory();
        }
    }

    void TriggerVictory()
    {
        hasWon = true;
        Time.timeScale = 0f;
        CongratulationsCanvas.SetActive(true);
        Debug.Log("You Win!");
    }

    public void RestartGame()
    {
        GameFlow.score = 50;
        GameFlow.plateNum = 0;
        GameFlow.plateXpos = 1;
        GameFlow.emptyPlateNow = -1;

        for (int i = 0; i < GameFlow.orderTimer.Length; i++)
        {
            GameFlow.orderTimer[i] = 20f;
            GameFlow.orderValue[i] = 0;
            GameFlow.plateValue[i] = 0;
        }

        Time.timeScale = 1f;
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
    }

    public void QuitGame()
    {
        SceneManager.LoadScene("MainMenu");
        Debug.Log("Exiting to main menu");
    }
}


## Score UI ##


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using TMPro;
using UnityEngine.UI;

public class ScoreUI : MonoBehaviour
{

    [SerializeField] private TMP_Text scoreText;
    [SerializeField] private Image scoreFillImage;
    [SerializeField] private int maxScore = 100;

   


    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        scoreText.text = "Vibe: " + GameFlow.score;

        float progress = (float)GameFlow.score / maxScore;
        progress = Mathf.Clamp01(progress);
        scoreFillImage.fillAmount = progress;
    }

    
}



## Game Flow ##


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using TMPro;

public class GameFlow : MonoBehaviour
{
    // All possible order values matching the textures
    private int[] possibleOrderValues = { 11001, 11011, 11101, 11111, 12001, 12011, 12101, 12111 };

    public static int[] orderValue = new int[3];
    public static int[] plateValue = new int[3];
    public static float[] orderTimer = { 20, 20, 20 };

    public static bool[] orderCompleted = new bool[3];

    public static int plateNum = 0;
    public static float plateXpos = 1;

    public Transform plateSelector;

    public MeshRenderer[] currentPic;

    public Texture[] orderPics;

    [SerializeField] private Texture blankTexture;

    public static float emptyPlateNow = -1;
    public static int score = 50;

    [SerializeField] private TMP_Text[] orderTimerTexts = new TMP_Text[3];

    private Dictionary<int, Texture> orderTextureMap;

    void Start()
    {
        // Build dictionary for cleaner assignment
        orderTextureMap = new Dictionary<int, Texture>
        {
            { 11001, orderPics[0] },
            { 11011, orderPics[1] },
            { 11101, orderPics[2] },
            { 11111, orderPics[3] },
            { 12001, orderPics[4] },
            { 12011, orderPics[5] },
            { 12101, orderPics[6] },
            { 12111, orderPics[7] }
        };

        // Generate initial random orders
        for (int i = 0; i < 3; i++)
        {
            currentPic[i].material.mainTexture = blankTexture;
            orderValue[i] = 0;
            orderTimer[i] = 0f;
            orderTimerTexts[i].text = "";
            
        }
        for (int i = 0; i < orderCompleted.Length; i++)
        {
            orderCompleted[i] = false;
        }
    }

    void Update()
    {
        // Plate selection
        if (Input.GetKeyDown("tab"))
        {
            plateNum += 1;
            plateXpos += 1;

            if (plateNum > 2)
            {
                plateNum = 0;
                plateXpos = 1;
            }
        }

        plateSelector.transform.position = new Vector3(plateXpos, 0.9f, 1);

        // Decrease order timers
        for (int i = 0; i < orderTimer.Length; i++)
        {
            if (orderValue[i] == 0 || orderCompleted[i]) continue;

            orderTimer[i] -= Time.deltaTime;

            if (orderTimer[i] <= 0)
            {
                Debug.Log("Order " + i + " expired. Replacing with new order.");
                ClearOrder(i);
                continue;
            }

            int secondsLeft = Mathf.CeilToInt(orderTimer[i]);
            orderTimerTexts[i].text = secondsLeft.ToString();

            if (orderTimer[i] < 10f)
            {
                orderTimerTexts[i].color = Color.red;
            }
            else
            {
                orderTimerTexts[i].color = Color.white;
            }
        }

       

    }

    public void GenerateRandomOrder(int index)
    {
        int randomOrder = possibleOrderValues[Random.Range(0, possibleOrderValues.Length)];
        orderValue[index] = randomOrder;
        plateValue[index] = 0;
        orderTimer[index] = 20f;
        orderCompleted[index] = false;

        if (orderTextureMap.ContainsKey(randomOrder))
        {
            currentPic[index].material.mainTexture = orderTextureMap[randomOrder];
            orderTimerTexts[index].text = "60";
            orderTimerTexts[index].color = Color.white;
        }
    }

    public void GenerateNextAvailableOrder()
    {
        for(int i = 0; i < orderValue.Length; i++)
        {
            if (orderTimer[i] <= 0f || currentPic[i].material.mainTexture == blankTexture)
            {
                GenerateRandomOrder(i);
                return;
            }
        }

        Debug.Log("No available empty order slot.");
    }

    public void CompleteOrder(int index)
    {
        Debug.Log("Order " + index + " completed");

        orderCompleted[index] = true;
        ClearOrder(index);
    }

    public void ClearOrder(int index)
    {
        orderTimer[index] = 0f;
        orderValue[index] = 0;
        plateValue[index] = 0;

        

        currentPic[index].material.mainTexture = blankTexture;
        orderTimerTexts[index].text = "";
        orderTimerTexts[index].color = Color.white;
    }

    private IEnumerator DelayedOrderGeneration(int index)
    {
        yield return new WaitForSeconds(2f);

        if (!orderCompleted[index])
        {
            yield break;
        }

        GenerateRandomOrder(index);
        orderCompleted[index] = false;
    }
}


## Click Place ##


using System.Collections;
using System.Collections.Generic;
using System.Runtime.CompilerServices;
using UnityEngine;

public class ClickPlace : MonoBehaviour
{
    public Transform cloneObj;
    public int foodValue;

    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    private void OnMouseDown()
    {
        if(gameObject.name == "bunBottom")
            Instantiate(cloneObj, new Vector3(GameFlow.plateXpos, 0.9f, 1f), cloneObj.rotation);

        if(gameObject.name == "bunTop")
            Instantiate (cloneObj, new Vector3(GameFlow.plateXpos, 1.5f, 1f), cloneObj.rotation);

        if (gameObject.name == "Cheese")
            Instantiate (cloneObj, new Vector3(GameFlow.plateXpos, 1.3f, 1f), cloneObj.rotation);

        if (gameObject.name == "Bacon")
        {
            Instantiate(cloneObj, new Vector3(GameFlow.plateXpos - .1f, 1.4f, 1f), cloneObj.rotation);
            Instantiate(cloneObj, new Vector3(GameFlow.plateXpos + .1f, 1.4f, 1f), cloneObj.rotation);
        }


        GameFlow.plateValue[GameFlow.plateNum] += foodValue;
        Debug.Log(GameFlow.plateValue[GameFlow.plateNum]+"  " + GameFlow.orderValue[GameFlow.plateNum]);
    }
}



## meatcon ##


using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class meatcon : MonoBehaviour
{
    public Transform cloneObj;

    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }

    private void OnMouseDown()
    {
        if (gameObject.name == "Burger")
            Instantiate(cloneObj, new Vector3(0f, 1.2f, .6f), cloneObj.rotation);
    }
}


## ServePlate ##


using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;

public class ServePlate : MonoBehaviour
{

    public int thisPlate;
    

    [SerializeField] private int correctScoreReward = 10;
    [SerializeField] public int wrongScorePenalty = 5;

    

    // Start is called before the first frame update
    void Start()
    {
        UpdateColliderState();
    }

    // Update is called once per frame
    void Update()
    {
        UpdateColliderState();
    }

    private void UpdateColliderState()
    {
        Collider col = GetComponent<Collider>();
        if (col != null)
        {
            col.enabled = GameFlow.orderTimer[thisPlate] > 0f;
        }
    }

    private void OnMouseDown()
    {
        if (GameFlow.orderTimer[thisPlate] <= 0f)
        {
            Debug.Log("No active order on plate " + thisPlate + ". Click ignored");
            return;
        }

        if (GameFlow.orderValue[thisPlate] == GameFlow.plateValue[thisPlate])
        {
            Debug.Log("Correct plate served. +" + correctScoreReward + " points");
            GameFlow.score += correctScoreReward;

            FindObjectOfType<GameFlow>().CompleteOrder(thisPlate);
        }
        else
        {
            Debug.Log("Incorrect plate served. -" + wrongScorePenalty + " points");
            GameFlow.score -= wrongScorePenalty;
            if (GameFlow.score < 0) GameFlow.score = 0;

            var orderTrigger = FindObjectOfType<OrderTrigger>();
            foreach (var point in orderTrigger.triggerPoints)
            {
                if (point.orderIndex == thisPlate && point.assignedAI != null)
                {
                    Debug.Log($"[ServePlate] Wrong order for slot {thisPlate}. Telling AI to leave");
                    point.assignedAI.ForceWalkAway();
                    break;
                }
            }

            FindObjectOfType<GameFlow>().ClearOrder(thisPlate);
        }

        GameFlow.emptyPlateNow = transform.position.x;
        StartCoroutine(platereset());
    }

    IEnumerator platereset()
    {
        yield return new WaitForSeconds(0.2f);
        GameFlow.emptyPlateNow = -1;
    }
}


## OrderTrigger ##


using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class OrderTrigger : MonoBehaviour
{
    [System.Serializable]
    public class TriggerPoint
    {
        public Transform triggerTransform;
        public int orderIndex;
        
        [HideInInspector] public bool isOccupied = false;

        [HideInInspector] public CustomerAI assignedAI = null;
    }

    public TriggerPoint[] triggerPoints;
    public GameFlow gameFlow;

    

    
    // Start is called before the first frame update
    void Start()
    {
        if (gameFlow == null)
        {
            gameFlow = FindObjectOfType<GameFlow>();
        }

        foreach (var point in triggerPoints)
        {
            point.isOccupied = false;
        }
    }

    public TriggerPoint GetRandomFreeTriggerPoint()
    {
        List<TriggerPoint> freePoints = new List<TriggerPoint>();

        foreach (var point in triggerPoints)
        {
            if (!point.isOccupied)
                freePoints.Add(point);
        }

        if (freePoints.Count == 0)
            return null;

        var selected = freePoints[Random.Range(0, freePoints.Count)];
        selected.isOccupied = true; 
        return selected;
    }

    public void FreeTriggerPoint(TriggerPoint point)
    {
        if (point == null) return;
        point.isOccupied = false;
    }


    public void TriggerOrderAtIndex(int index)
    {
        if (index < 0 || index >= triggerPoints.Length) return;

        int orderSlot = triggerPoints[index].orderIndex;

        Debug.Log("Order triggered at index " + index + " by AI arrival");
        gameFlow.GenerateRandomOrder(orderSlot);
    }
    // Update is called once per frame
    void Update()
    {
        
    }

    public void TriggerOrder()
    {
        Debug.Log("Order triggered. ");
        gameFlow.GenerateNextAvailableOrder();
    }
}


## CustomerAI ##


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.AI;

public class CustomerAI : MonoBehaviour
{
    public Transform orderTriggerPoint;
    public Transform walkAwayPoint;


    private OrderTrigger.TriggerPoint currentTriggerPoint;
    private NavMeshAgent agent;
    private OrderTrigger orderTrigger;

    private bool hasOrdered = false;
    private bool orderCompletedOrExpired = false;
    private bool isWalkingAway = false;
    

    private void Awake()
    {
        agent = GetComponent<NavMeshAgent>();
    }

    public void AssignTriggerPoint(OrderTrigger.TriggerPoint point)
    {
        currentTriggerPoint = point;
        agent.SetDestination(currentTriggerPoint.triggerTransform.position);
    }

    // Start is called before the first frame update
    void Start()
    {
        

        if (currentTriggerPoint == null )
        {
            Debug.LogWarning("No free trigger points available. Destroying AI");
            Destroy(gameObject);
            return;
        }

        
        
    }

    private void OnDrawGizmos()
    {
        if (walkAwayPoint != null)
        {
            Gizmos.color = Color.green;
            Gizmos.DrawSphere(walkAwayPoint.position, 0.3f);
            Gizmos.DrawLine(transform.position,walkAwayPoint.position);
        }
    }

    void MoveAway()
    {
        if (walkAwayPoint != null)
        {
            agent.SetDestination(walkAwayPoint.position);
        }
    }

    // Update is called once per frame
    void Update()
    {
        if (!hasOrdered && hasReached(agent, currentTriggerPoint.triggerTransform.position))
        {
            hasOrdered = true;

            int index = System.Array.IndexOf(orderTrigger.triggerPoints, currentTriggerPoint);
            Debug.Log($"[AI] triggering order at index {index}");
            orderTrigger.TriggerOrderAtIndex(index);   
            
        }

        if (hasOrdered && !orderCompletedOrExpired)
        {
            int orderIdx = currentTriggerPoint.orderIndex;

            if (GameFlow.orderCompleted[orderIdx]) 
            {
                Debug.Log($"[AI] Order {orderIdx} completed. walking away.");
                orderCompletedOrExpired = true;
                isWalkingAway = true;
                MoveAway();
            }
            else if (GameFlow.orderTimer[orderIdx] <= 0)
            {
                Debug.Log($"[AI] Order {orderIdx} expired. Walking away.");
                orderCompletedOrExpired= true;
                isWalkingAway = true;
                MoveAway();
            }
        }


        if (isWalkingAway && hasReached(agent, walkAwayPoint.position)) 
        {
            Debug.Log($"{gameObject.name} reached WalkAwayPoint. Despawning");

            orderTrigger.FreeTriggerPoint(currentTriggerPoint);
            currentTriggerPoint.assignedAI = null;
            Destroy(gameObject);
            AIManager.Instance.SpawnNewAI();

        }

    }

    bool hasReached(NavMeshAgent agent, Vector3 destination)
    {
        return !agent.pathPending && agent.remainingDistance <= agent.stoppingDistance;
    }

    public void SetOrderTrigger(OrderTrigger trigger)
    {
        orderTrigger = trigger;
    }

    public void ForceWalkAway()
    {
        if (isWalkingAway || orderCompletedOrExpired) return;

        Debug.Log("[AI] Recieved wrong order. Walking away.");
        isWalkingAway = true;
        orderCompletedOrExpired = true;
        MoveAway();
    }
}


## AIManager ##


using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.AI;

public class AIManager : MonoBehaviour
{
    public static AIManager Instance;
    public NavMeshAgent agent;

    public GameObject aiPrefab;
    public Transform aiSpawnPoint;
    public OrderTrigger orderTrigger;
    public Transform walkAwayPoint;

    private void Awake()
    {
        if (Instance == null)
        {
            Instance = this;
        }
        else
        {
            Destroy(gameObject);
        }
    }

    public void SpawnNewAI()
    {
        var triggerPoint = orderTrigger.GetRandomFreeTriggerPoint();

        if (triggerPoint == null)
        {
            Debug.Log("No free trigger points - not spawning AI");
            return;
        }

        GameObject ai = Instantiate(aiPrefab);
        var aiMovement = ai.GetComponent<CustomerAI>();

        aiMovement.walkAwayPoint = walkAwayPoint;
        aiMovement.SetOrderTrigger(orderTrigger);
        aiMovement.AssignTriggerPoint(triggerPoint);

        triggerPoint.assignedAI = aiMovement;
    }

  


    // Start is called before the first frame update
    private void Start()
    {
        SpawnNewAI();
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}

