## FPS Controller

IMPORT System.Collections, System.Collections.Generic, UnityEngine

PUBLIC CLASS FPSController : MonoBehaviour

	public float walkingSpeed 
	public float runningSpeed 
	public float jumpSpeed 
	public float gravity 
	public Camera playerCamera
	public float lookSpeed 
	public float lookXlimit
       
	CharacterController characterController
	Vector3 moveDirection = Vector3.zero 
	float rotationX = 0
	public bool canMove = true
	
START

		characterController = GetComponent<CharacterController>()
		LOCK CURSOR
ENDSTART

UPDATE

		Vector3 forward = transform.TransformDirection(Vector3.forward)
		Vector3 right = transform.TransformDirection(Vector3.right)
		isRunning = Input.GetKey(Keycode.LeftShift)
		*IF (canMove & isGrounded)
			IF (isRunning)
				currentSpeed = (runningSpeed) * Input.GetVerticalAxis
			ELSE
				currentSpeed = (walkingSpeed) * Input.GetVerticalAxis
			ENDELSE

			ENDIF

			currentSpeed = 0
			ENDIF	
	*Apply the same method for Y speed
		movementDirectionY = moveDirection.y
		moveDirection = (forward * currentSpeedX) + (right * currentSpeedY)
		IF (Input.GetButton(“Jump”) && canMove && characterController.isGrounded)
			moveDirection.y = jumpSpeed
		ELSE
			moveDirection.y = movementDirectionY
		ENDELSE
		ENDIF
		IF (!characterController.isGrounded)
			moveDirection.y -= gravity * Time.deltaTime
		ENDIF
	characterController.Move(moveDirection * Time.deltaTime)

	IF (canMove)
		rotationX += -Input.GetAxis("Mouse Y") * lookSpeed
            	rotationX = Mathf.Clamp(rotationX, -lookXLimit, lookXLimit)
                playerCamera.transform.localRotation = Quaternion.Euler(rotationX, 0, 0)

            		transform.rotation *= Quaternion.Euler(0, Input.GetAxis("Mouse X") * lookSpeed, 0)
	ENDIF
ENDUPDATE

ENDCLASS

## FIREBALL

IMPORT System.Collections, System.Collections.Generic, UnityEngine

PUBLIC CLASS Fireball : MonoBehaviour

	public Camera playerCamera
        private Vector3 destination
    	public GameObject fireball
    	public Transform LeftHandFirePoint, RightHandFirePoint
    	private bool leftHand
   	private Transform firePoint
    	public float fireballSpeed 
    	public Rigidbody rb
    	public float arcRange 

	UPDATE
		IF (Input.GetButtonDown("Fire1"))
			ShootFireball
		ENDIF
	ENDUPDATE
		FUNCTION ShootFireball
			Raycast ray = playerCamera.ViewportPointToRay(new Vector3(0.5f, 0.5f, 0))
			RaycastHit hit
			IF (Raycast (ray, out hit))
				Destination = hit.point
			ELSE
				Destination = ray.GetPoint
			ENDELSE
			ENDIF
			IF (leftHand)
				leftHand = false
				InstantiateFireball(LeftHandFirePoint)
			ELSE
				leftHand = true
				InstantiateFireball(RightHandFirePoint)
			ENDELSE
			ENDIF
		ENDFUNCTION

		FUNCTION InstantiateFireball (firePoint)
			fireballObj = Instantiate (fireball, firePoint.position, Quaternion.identity) as GameObject
			fireballObj.GetComponent<Rigidbody>().velocity = (destination - firePoint.position).normalized * fireballSpeed
			ITWEEN PunchPosition(fireballObj, new Vector3 (Random.Range(-arcRange, arcRange), Random.Range(-arcRange, arcRange),0), Random.Range(0.5f, 2f))
		ENDFUNCTION

ENDCLASS
		
## TELEKINESIS

IMPORT System.Collections, System.Collections.Generic, UnityEngine

PUBLIC CLASS Telekinesis: MonoBehaviour

        public Camera playerCamera
    	public float interactionDistance
    	public Transform holdPosition
    	public float attractionSpeed
   	public float minThrowForce
    	public float maxThrowForce 
    	private float throwForce
    	private GameObject heldObject
    	private Rigidbody rbOfHeldObject
    	private bool holdsObject = false
    	private Vector3 rotateVector = Vector3.one

START

        throwForce = minThrowForce

ENDSTART

UPDATE

        IF (Input.GetMouseButton(0) && !holdsObject)
               Raycast
        ENDIF

        IF (Input.GetMouseButton(1) && holdsObject)
               float lightSpeed 
               float amount
               float randSin
               randSin = Mathf.Sin(Time.time * lightSpeed) * amount

               heldObject.transform.position = new Vector3 (heldObject.transform.position.x, heldObject.transform.position.y+randSin, heldObject.transform.position.z)
               
               float diff = 0.001f
               throwForce += 0.1f
               rotateVector = new Vector3(rotateVector.x +diff,rotateVector.y+diff,rotateVector.z+diff)
        ENDIF
  
        IF (Input.GetMouseButtonUp(1) && holdsObject)
               ShootObject()
        ENDIF
    
        IF (Input.GetKeyDown(KeyCode.F) && holdsObject)
               ReleaseObject();
        ENDIF

        IF (holdsObject)
               RotateObject()
        ENDIF

        IF (CheckDistance() >= 1f)
               MoveObjectToPosition()
        ENDIF
    
ENDUPDATE

ENDCLASS

               








			
		
